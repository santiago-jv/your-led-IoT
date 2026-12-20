# Your LED

A React interface controls an LED through an Express server and Johnny-Five. The server waits for the board's ready event before listening on port 8080.

## Hardware and setup

Use a compatible board running Firmata and a current-limited LED circuit connected to PWM pin 11. Check the pin in `backend/index.js` against your board before connecting it.

Start the backend in one terminal from the repository root.

```sh
cd backend
npm ci
npm start
```

Check the API address in `frontend/src/services/httpServices.js`. In a second terminal at the repository root run `cd frontend && npm ci && npm start`.

## HTTP controls

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/led` | Read the current state |
| POST | `/toggle` | Switch the LED on or off |
| POST | `/brightness/:value` | Change the brightness |

Keep the hardware server on a trusted local network. If it never starts listening, verify the USB connection, serial access and board firmware.
