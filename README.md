# WTA Dashboard

Front-end UI for the **Onwords Water Tank Wireless Automation** debug & monitoring console.

Live demo: https://nikhil8182.github.io/wta-dashboard/

## What this is

A single-file HTML dashboard (~1500 lines) built to drive a Wio-E5 LoRa development workflow — flashing, board chat, live serial streams, and state telemetry. It's the visible layer of a larger Flask-backed tool used during firmware bring-up.

## Static demo caveat

The live link above renders the UI but is **not connected to any backend**. All interactive buttons call `/api/*` endpoints that exist only when the Python debug app is running locally alongside the firmware. The page is published here purely as a design/UI reference.
