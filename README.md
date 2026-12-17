<img src="docs/visual/banner.svg" width="100%" alt="CellOps · 5G cell configuration and recovery" />

<p align="center"><a href="README_CN.md">中文</a> &nbsp;·&nbsp; <a href="docs/recovery.md">Restart case</a> &nbsp;·&nbsp; <a href="#from-a-change-request-to-a-verified-result">Checklist</a> &nbsp;·&nbsp; <a href="https://github.com/ihffu3">Yuchang Zhu</a></p>

<h1 align="center">CellOps · 5G cell configuration and recovery</h1>

<p align="center"><strong>5G SA</strong> · Open5GS · gNB · Python and Qt on Windows</p>

A base station's management page can come back online while the control connection to the core is still down. CellOps tracks configuration, N2 signalling and subscriber service separately so that an operator can tell **what recovered and what still needs testing**.

<img src="docs/visual/recovery.svg" width="100%" alt="Illustrative verification order. Acknowledgement, management readback, N2 and UE service are checked separately." />

I independently developed the Windows desktop application for a 5G SA lab network. It coordinates Open5GS and gNB configuration using a Python / PySide6 console, SQLite records, SSH and a base station web interface.

## From a change request to a verified result

| Stage | Engineering question | Evidence retained |
| --- | --- | --- |
| Compare | Do the advertised PLMN and tracking area agree with the core? Is the requested DNN available on the selected slice? | Field-level differences across the relevant network functions |
| Prepare | Can the previous state be restored? | Pre-change snapshot, intended values and scope |
| Apply | Did the device actually accept the new settings? | Operation status plus independent parameter readback |
| Recover | If the client exits, what has the device already done? | Persisted transaction state and renewed observations |
| Verify | Can a terminal actually use the service? | Separate management, N2/SCTP and UE checks |

## What happens when the client exits?

During a controlled restart test the client exited after the device accepted the request. A new client resumed observation from the recorded operation. It did **not** send a second restart. Management access recovered first. N2 recovered later. The [illustrated sequence](docs/recovery.md) shows how to avoid prematurely reporting success.

The desktop workflow was exercised with selected parameter changes and restoration on a lab setup. A separate development regression run passed **565 automated checks** without connecting to equipment. Those checks cover software behavior. They do not certify a network deployment.

This repository documents design and verification. It contains no operational source code, device settings, customer data or field logs.
