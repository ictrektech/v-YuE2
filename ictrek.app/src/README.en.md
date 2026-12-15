# v-YuE2 __APP_VERSION__

Keep app storage when upgrading and explicitly select the matching canonical Profile. `amd` → `amd-cuda`, `amd-without-cuda` → `amd-cpu`, `arm` → `arm-cuda`, `arm-without-cuda` → `arm-cpu`, `l4t` → `jetson-orin`, `thor-spark` → `jetson-thor`. On a device that reports DGX Spark, select `dgx-spark` for the old `thor-spark`. Provide the new `profiles` explicitly for API upgrades. Select the matching old Profile on rollback. Application APIs stay the same.

In VOS, open **Application Management → App Drawer → v-YuE2 → API documentation**.

Free local song studio. No weights are bundled. Open through VOS, review model licenses, then let a model administrator request selected downloads through V-Scheduler from vivibit on ModelScope. Individual creator permission is not company commercial authorization. Songs and settings are private per account; shared models are managed in V-Scheduler.

https://github.com/ictrektech/v-YuE2

## Models and providers

Prepare models selects the recommended local files and downloads through V-Scheduler. Providers selects account-visible V-Scheduler models by writing, cover and speech-recognition capability. Configure all upstreams and provider credentials in V-Scheduler; the app does not store OpenRouter keys.

## Local compute admission

Native jobs start only after V-Scheduler grants a resource permit, respecting priority, budgets and stop requests. Resources return only after native exit and model unloading. Uncalibrated hardware, model sets and inputs are rejected. External cloud models pass through V-Scheduler without local compute permits while retaining user authorization and model visibility checks. See the project README for current calibration coverage; downloaded files do not authorize computation.

## Offline startup and storage

Offline startup requires cached images for the selected platform and the original writable storage. The app recreates its temporary runtime directory. Keep the hidden .vos-volume-id file with the data. If the log shows VOS storage not ready, restore the original mount and marker before enabling the app again. Online features still require connectivity. APIs, ports and authentication are unchanged. If the first start left only an empty .vos-volume-id in the data directory and no separate verification file, the app recovers on the next start. If other data accompanies an empty marker or the files disagree, check the original volume and keep both files intact.
