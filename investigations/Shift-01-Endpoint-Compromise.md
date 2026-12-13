# Shift 01 | Endpoint Compromise & Cryptojacking

**Training exercise:** September 2026 | **Context:** Morning Watch

## Executive summary

The simulated investigation identified an endpoint compromise following execution of an untrusted software installer. The available telemetry supported an assessment of unauthorised cryptocurrency mining, persistence and weakened endpoint protection.

## Investigation and findings

- Correlated browser download history with installer and subsequent process activity.
- Identified startup persistence and changes to endpoint protection settings.
- Reviewed network communication associated with mining activity and external content retrieval.
- Associated sustained processor utilisation with unauthorised mining activity.

## Benign alert classification

Other alerts were assessed against business context, including an authorised software build, approved software deployment, routine financial activity and a scheduled backup. These were classified as benign in the original report.

## Recommended response

Isolate the affected endpoint, preserve forensic evidence, restrict suspicious communications, restore endpoint protection, remove unauthorised persistence and hunt for related activity. Consider credential resets and rebuild from a trusted baseline before returning the endpoint to service.

## Evidence limitations

Credential theft, business data theft, the exact purpose of the retrieved external content and wider compromise were not established. No lateral movement was detected in the available telemetry. These findings are based on the original simulated report (pp. 2–7); recommended actions are not represented as completed.
