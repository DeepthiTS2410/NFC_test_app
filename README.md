# ST25 NFC Lab

Android test application for a Samsung Galaxy S25 sending images and arbitrary binary data to a **powered ST25DV64KC + I²C MCU**. Uses Android `NfcV` and the ST25DV fast transfer mailbox. Default test payload: **8192 bytes**.

Status: source implementation; not yet compiled or tested against physical hardware in the authoring environment. The included GitHub Actions workflow is the first build/verification gate. A successful CI build does not validate RF behavior on a phone.

## Build an APK using GitHub Actions

1. Create an empty repository in your GitHub account.
2. Extract this package. Push the **contents of NfcLab** to the repository root. The root must contain `settings.gradle`, `app/`, and **`.github/workflows/android.yml`**. Include hidden files; do not upload just the ZIP.
3. Open **Actions → Build Android APK**. A push starts the workflow; you can also choose **Run workflow** on the default branch.
4. After the build succeeds, open the run and download the **ST25-NFC-Lab-debug** artifact. Extract `app-debug.apk` and install it on the S25.

Example after creating the empty remote repository (replace OWNER/REPO):

```sh
cd NfcLab
git init -b main
git add .
git commit -m "Add ST25DV Android NFC test application and APK CI"
git remote add origin https://github.com/OWNER/REPO.git
git push -u origin main
```

The workflow uses Java 17, Gradle 8.11.1, Android Gradle Plugin 8.9.2, SDK 35, and Build Tools 35.0.0. It runs unit tests, Android lint, and `assembleDebug`; test/lint reports are uploaded separately. It needs no signing secrets. GitHub must have Actions enabled. Artifacts expire after 14 days. This workflow targets GitHub.com hosted Linux runners.

This is a debug APK for validation. Each clean runner can generate a different debug signing key; uninstall an older build if Android reports a signature mismatch (uninstalling clears app data). A release/distribution signing setup is outside this test repository.

No Gradle wrapper binary is bundled: CI installs the exact Gradle version through `gradle/actions/setup-gradle`. For local builds install JDK 17, Gradle 8.11.1 and SDK 35, set `ANDROID_HOME` or `local.properties`, then run:

```sh
gradle testDebugUnitTest lintDebug assembleDebug
```

## Board setup

The ST25DV is a dynamic NFC tag, not an active NFC reader. The phone is the ISO15693 reader. The MCU consumes the mailbox over I²C and responds using the protocol in [PROTOCOL.md](PROTOCOL.md).

- Provide VCC and an antenna suitable for the board. Mailbox operation requires VCC.
- Configure the board for fast transfer mode (static FTM configuration and dynamic MB_EN), using your board's ST driver and configuration credentials where applicable. The app deliberately does not change permanent tag configuration, EEPROM, or passwords.
- Integrate [firmware/nfc_lab_receiver.c](firmware/nfc_lab_receiver.c). Supply the SHA-256 callback and your board's I²C/mailbox transport. It is a portable protocol handler, **not a flashable board firmware image**.
- Allocate the receiver state statically (over 8 KB RAM); default capacity is 8192 bytes. Increase `NL_CAPACITY` only when your MCU has enough RAM. App imports are capped at 1 MiB; firmware may reject files exceeding its own capacity.
- MCU loop: detect RF_PUT_MSG, read the entire message, pass it to `nl_accept`, then write the returned ACK when the mailbox is free. Finish reading the last byte and issue STOP before writing the ACK. Handle I²C errors and timeouts with your board driver.
- Only consume the payload when `state.verified` is true. Set/reset application state appropriately before another test. On interrupted transfers, drain outstanding mailbox messages before re-arming; reset protocol state if desired.

The app checks the ST manufacturer UID and uses ST custom commands. It does not positively identify the exact ST25DV variant: tap only the intended ST25DVxxKC hardware. The included application protocol is custom; existing ST demo firmware will need adaptation. It is not ST's proprietary demo transfer protocol.

## Run a transfer

1. Enable NFC, unlock the S25, and open **ST25 NFC Lab**.
2. Use the default 8192-byte ramp, choose an image/file, generate a deterministic random pattern, or enter UTF-8/hex data. Images are sent as their original file bytes with MIME type; there is no resizing or pixel conversion.
3. Start with a 192-byte payload chunk and 5000 ms MCU ACK timeout.
4. Select **Arm send**, then place the phone's NFC antenna over the board antenna. Hold still until completion.
5. **PASS** requires an application ACK for every frame and a final MCU-computed SHA-256 matching the phone. Export the result/log as JSON if needed.

At 192 payload bytes per DATA frame, 8192 bytes use 43 DATA messages plus START and END. Every message requires an ACK. No throughput guarantee is made; antenna alignment, Android NFC behavior, MCU polling, mailbox watchdog, and I²C handling all affect timing.

The ACK timeout bounds application polling between NFC calls. Android controls the duration of an individual `NfcV.transceive` call; cancellation closes the connection to interrupt pending I/O.

Phone movement, leaving the app, locking the device, an invalid ACK, or a missing MCU response causes cancellation/failure. No automatic resend or resume is attempted after an ambiguous write. Clear/drain the board's outstanding message and re-arm to restart from byte zero with a new session ID.

Transfers are finite byte sequences, split into successive mailbox exchanges. Continuous background streaming, receive-to-phone, raw EEPROM programming, BLE/Wi-Fi handover, and production authentication/encryption are not implemented. SHA-256 and CRC32 check integrity, not peer identity.

## Validation

CI unit tests exercise the actual Java framing/transfer engine using a simulated ST mailbox: zero-length and binary payloads, 8 KB transfer, transceive-size clamping, CRC corruption, malformed input, bad session/hash ACKs, missing ACK, busy mailbox, and absent power. They do not emulate Android's RF stack or execute the portable C receiver.

Hardware acceptance checklist:

- Send ramp and random 8192-byte buffers. Compare MCU bytes independently and require PASS.
- Send a small PNG/JPEG and compare the full file hash on the embedded side.
- Try lengths 0, 1, 191, 192, 193, and 8192; then vary chunk size.
- Disable FTM, remove VCC, omit MCU ACKs, inject a bad ACK/CRC/hash, and break the RF link midway. Each must avoid PASS.
- Retry after draining/resetting the mailbox. Confirm no stale ACK is accepted.
- Repeat with the actual phone case, antenna position, and desired MCU workload. Save JSON reports.

## References

- [ST25DVxxKC datasheet DS13519](https://www.st.com/resource/en/datasheet/st25dv64kc.pdf): mailbox behavior and RF custom commands.
- [Android NfcV](https://developer.android.com/reference/android/nfc/tech/NfcV): ISO15693 transport and transceive limits.
- [AGP 8.9 compatibility](https://developer.android.com/build/releases/agp-8-9-0-release-notes): pinned Java/Gradle/SDK combination.
- [Gradle setup action](https://github.com/gradle/actions/tree/main/setup-gradle): CI Gradle installation.
