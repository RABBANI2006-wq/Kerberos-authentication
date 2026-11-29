# Kerberos Authentication Simulation

A Python simulation of the Kerberos authentication protocol, with machine-learning-based detection of suspicious authentication activity. Built for learning and runs in Google Colab.

## Overview

Kerberos is a ticket-based network authentication protocol. It lets a user prove their identity to services without ever sending a password over the network. This project:

1. Simulates the full Kerberos flow (AS, TGS, and AP exchanges).
2. Generates synthetic Kerberos logs and detects attacks with machine learning.
3. Visualizes the protocol and the detection results.

## How Kerberos Works

| Step | Exchange | Description |
|------|----------|-------------|
| 1 | AS-REQ / AS-REP | Client asks the Authentication Server for a Ticket Granting Ticket (TGT). |
| 2 | TGS-REQ / TGS-REP | Client presents the TGT and receives a service ticket. |
| 3 | AP-REQ / AP-REP | Client presents the service ticket and the service proves its identity back (mutual authentication). |

## Features

- Full AS, TGS, and AP exchange simulation
- Password-derived keys using PBKDF2
- Symmetric encryption of tickets and authenticators with Fernet
- Ticket expiry, clock-skew checks, and replay protection
- Test cases: valid login, wrong password, replay attack, unknown user
- Anomaly detection for brute-force and Kerberoasting-like behavior
- Matplotlib plots: protocol sequence diagram, PCA scatter, score histogram, confusion matrix

## Tech Stack

- Python 3
- NumPy: synthetic log generation
- scikit-learn: IsolationForest, StandardScaler, PCA, metrics
- Matplotlib: visualizations
- cryptography: Fernet encryption

## Getting Started

### Run in Google Colab

1. Open [Google Colab](https://colab.research.google.com).
2. Create a new notebook and paste the code into separate cells.
3. Run the cells in order with **Runtime → Run all**.

### Run locally

```bash
pip install numpy scikit-learn matplotlib cryptography
```

## Project Structure

| Component | Purpose |
|-----------|---------|
| `KDC` | Key Distribution Center (Authentication Server and Ticket Granting Server) |
| `Service` | Target service that validates tickets |
| `Client` | User that logs in and requests access |
| Detection module | Generates logs and runs IsolationForest |

## Security Tests Included

- **Wrong password:** the client cannot decrypt the AS reply, so login fails.
- **Replay attack:** a reused authenticator is rejected.
- **Unknown user:** the KDC rejects users not in its database.

## Anomaly Detection

Synthetic hourly records contain four features: failed AS requests, TGS requests, distinct services, and hour of day. An IsolationForest flags two attack patterns:

- **Brute force:** many failed AS requests.
- **Kerberoasting-like:** many TGS requests across many services.

On the synthetic dataset, the model detected about 96% of attacks with almost no false alarms. Real-world performance will differ.

## Disclaimer

This is an educational simulation, not a production Kerberos implementation. For real systems, use MIT Kerberos or Active Directory.

## License

MIT License
