# Automarshal system overview

This repository now contains a concise technical summary of the Automarshal product family based on the vendor brochure published by Mallenom Systems:

- Source brochure: https://www.mallenom.ru/Docs/AM/Automarshal_Brochure.pdf

## What Automarshal is

Automarshal is an automatic vehicle access and monitoring platform built around license plate recognition. The brochure positions it as a system for:

- controlled entry and exit at gates and barriers
- transport access lists and guest pass workflows
- integration with access control, video surveillance, and parking systems
- monitoring and reporting for parking, logistics, and residential sites
- embedding number plate recognition into third-party products through SDK and service APIs

## Contents

- [System overview](docs/system-overview.md)

## Key points from the brochure

- Runs on Windows or Linux
- Supports PostgreSQL for durable storage and fast access to event data
- Offers a web client for remote monitoring and pass management
- Can integrate with barriers, LED panels, card readers, GSM modules, and other external devices
- Supports integrations with ACS, parking, car wash/service, and residential access systems
- Includes SDK options for .NET, COM/OLE, HTTP-based service integration, and RabbitMQ-based event delivery

## Note

The documentation in this repository is a distilled system-level summary created from the brochure. It is useful for orientation and architectural discussions, but it should not be treated as a substitute for vendor integration manuals or product datasheets.
