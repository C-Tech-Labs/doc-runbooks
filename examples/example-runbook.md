# Restart the NX Witness Service (Ubuntu)

Routine restart procedure for the NX Witness video management service on Ubuntu nodes. Use during maintenance windows or when directed by an incident commander.

## Metadata
- **Owner:** Video Platform / SRE
- **Last review date:** 2024-06-01
- **Severity:** Medium
- **Change type:** Planned maintenance
- **Systems impacted:** nx-witness-api on `video-edge-*` hosts
- **Blast radius controls:** Drain traffic via load balancer before restart; handle one node at a time.
- **Communication plan:** Post start/end updates in `#ops-video` and update the maintenance calendar entry.

## Preconditions and safety checks
- [ ] VPN + bastion access confirmed; sudoer privileges available.
- [ ] Active incidents checked; no ongoing video ingestion issues.
- [ ] Backups confirmed for `/var/lib/networkoptix/`.
- [ ] Dependent datastores (PostgreSQL, object storage) healthy per dashboards.

## Steps
1. **Identify target host**
   ```bash
   export HOST=video-edge-01.c-tech-labs.internal
   ssh $HOST
   ```
2. **Drain from load balancer**
   ```bash
   # Mark node as out of rotation
   kubectl --context=l4-mgmt annotate node $HOST l4/drain=true --overwrite
   ```
   - Expected: traffic shifts off the node within 2 minutes (check `l4/requests_per_second`).
3. **Verify service status before restart**
   ```bash
   sudo systemctl status networkoptix-server
   sudo tail -n 50 /var/log/networkoptix/server.log
   ```
4. **Restart the service**
   ```bash
   sudo systemctl restart networkoptix-server
   sudo systemctl status networkoptix-server --no-pager
   ```
   - Expected: service enters `active (running)` within 30 seconds.
5. **Post-restart validation**
   ```bash
   curl -f http://localhost:7001/healthz
   journalctl -u networkoptix-server -n 20 --since "-5m"
   ```
   - Expected: health endpoint returns HTTP 200; logs show no errors.
6. **Return node to rotation**
   ```bash
   kubectl --context=l4-mgmt annotate node $HOST l4/drain=false --overwrite
   ```
7. **Confirm traffic restored**
   - Check load balancer dashboard for the node returning to steady RPS within 5 minutes.

## Rollback
- If health check fails or error rate spikes, roll back by reapplying the previous service configuration:
  ```bash
  sudo systemctl stop networkoptix-server
  sudo cp /etc/networkoptix/server.conf.backup /etc/networkoptix/server.conf
  sudo systemctl start networkoptix-server
  ```
- Keep node drained until the incident commander approves reintegration.

## Validation
- Health checks stable for 10 minutes.
- No errors in `journalctl -u networkoptix-server`.
- Video stream monitoring shows no dropped segments.

## Communications
- Post completion summary in `#ops-video` with host, timestamp, and validation notes.
- Update maintenance calendar entry with outcome and follow-up items.
