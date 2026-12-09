# SCADA Zero: first-run acceptance checks

Use this checklist on a **fresh, local checkout of the simulated T-101 lab**. It checks the path from the Node-RED model through Mosquitto to the FUXA screen. It does not validate a production deployment. Keep all ports bound to loopback and never connect the lab to plant equipment.

## 1. Check the containers and publish the HMI

Run these from the repository root:

```bash
docker compose config --quiet
docker compose up -d
docker compose ps
```

Wait for the services to start. Open [FUXA](http://localhost:1881) and [Node-RED](http://localhost:1880) on the same machine. Generate the project only against this dedicated lab instance: the generator replaces its FUXA project.

```bash
(cd generator && python3 build_project.py)
```

Check all four printed results: the project upload plus `set-device`, `charts` and `set-view`. Each should show a successful HTTP status. Read the output even if the shell command exits successfully; the generator can print `FAILED` without returning a nonzero status.

## 2. Check live telemetry without changing the process

```bash
docker compose exec -T mosquitto mosquitto_sub \
  -h 127.0.0.1 -t 'northwind/rotterdam/T101/level' -C 5 -W 15
```

Expect five numeric tank-level samples between 0 and 100. Five equal samples can occur; wait through part of a cycle and repeat if you need to see the level change. This checks live data reaching the broker, not just an HTTP service responding.

Refresh FUXA and check the **T-101 Rotterdam** screen. Compare the tank level to a fresh broker sample at the same point in the cycle; allow for rounding and the time between readings. Let the simulation run for several minutes, then check that **T-101 Trend** has accumulated level, inflow and outflow data. The raw MQTT samples, the live screen and the trend are three distinct checks.

## 3. Isolate a failure before rebuilding anything

| Observation | First check |
| --- | --- |
| Containers fail to start, or the browser cannot connect | Run `docker compose ps` and `docker compose logs --tail=80`; check whether another local process already owns the port. |
| The screen opens, but the broker sample times out | Run `docker compose logs --tail=80 nodered mosquitto`. Confirm the T-101 flow is loaded and the Node-RED MQTT output is connected. |
| Samples arrive, but the mimic is blank or values never update | Review the generator's four status lines. Check the `level` entry in `generator/tags.py` and confirm its generated tag ID, `t101_level`, matches the device and view references. An SVG drawing alone does not prove the binding is working. |
| Live values work, but the trend stays blank | Allow several minutes for history, select a range covering the current run, and check `docker compose logs --tail=80 fuxa` for storage errors. |

For a useful run report, record the commit SHA, OS, Docker Compose version, the four generator statuses, a broker sample and whether the corresponding screen and trend worked. Redact any unrelated local details. When finished, `docker compose down` stops the lab without deleting its named volumes.
