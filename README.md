# Clinic desk: web app for a doctor and a compounder

A React app for a small clinic. The compounder registers a patient at the front desk. The doctor sees the patient in a list, writes notes and chooses medicines.

## How it works

```mermaid
flowchart LR
    L[Login] --> C[Compounder]
    L --> D[Doctor]
    C --> R[Register a patient]
    R --> Q[Patient list]
    Q --> D
    D --> P[Notes and medicines]
    P --> A[(API server)]
    R --> A
```

| Page | Path | Who uses it |
|---|---|---|
| Login | `/login` | Doctor and compounder |
| Register a patient | `/register_patient` | Compounder |
| Appointments and prescription | `/doctor_appointment` | Doctor |

## Run it

```bash
git clone https://github.com/SaiNikhilk2002/doctorfrontend && cd doctorfrontend
npm install
npm start        # http://localhost:3000
```

The API server is a separate project and is not in this repository. Its address is written inside the files in `src/components`. Change it to your own server before you log in.

## Built with

React 18, React Router 6, React Select for the medicine search, SweetAlert2 for messages, Create React App.

## Limits

This is an early project, and it is **not ready for real patient data**:

- The page calls the API over plain `http`, without a login token.
- A page is not protected. Anyone who knows the path can open it.
- The server address should come from an environment variable.
- The list of medicines is sample data.

## Author

**Sai Nikhil Kammari** · [LinkedIn](https://www.linkedin.com/in/sai-nikhil22) · [GitHub](https://github.com/SaiNikhilk2002)
