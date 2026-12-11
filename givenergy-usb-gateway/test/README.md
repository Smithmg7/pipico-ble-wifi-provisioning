# Test OTA channel — NOT for production devices

Read only by bench-test builds of the USB OTA gateway (built with `-DOTA_TEST_CHANNEL=ON`).
Production devices read `../latest.json`.

- `firmware/Pi_pico_ha_control_2.1.1.uf2`, `_2.1.3.uf2` — good A/B OTA images
- `firmware/Pi_pico_ha_control_2.1.2-badfw.uf2`, `_2.1.4-badfw.uf2` — deliberately hang before buying (TBYB rollback test)
