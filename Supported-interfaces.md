# Supported interfaces

CalibraX is compatible with J2534 pass-thru devices. Real-world behavior varies device to device, so here is what has actually been tried:

| Interface | Status |
| --------- | ------ |
| Scanmatik 2 Pro (SM2 Pro) | ✅ Validated |
| Autel MaxiFlash / V200 | ⚠️ Untested |
| Drew Technologies Mongoose Pro | ⚠️ Untested |

"Untested" does not mean unsupported: it means nobody has confirmed it against a real ECU yet. If you try one of these (or another J2534 device) and it works (or doesn't), open an issue so this list can be updated.
