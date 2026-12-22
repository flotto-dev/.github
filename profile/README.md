<p align="center">
  <a href="https://flotto.dev"><img src="banner.png" width="100%" alt="Flotto. Firmware, onboarding and logs for your fleet. A rollout drawn as a line with stations at 10, 25, 50 and 100 percent, now at 25."></a>
</p>

**Flotto is a self-hosted server for Zephyr and ESP-IDF devices.** It rolls out firmware in steps, enrolls new devices, keeps their logs and metrics, and sends them commands. One Go binary with Postgres and any S3-compatible store.

**[Website](https://flotto.dev)** &nbsp;·&nbsp; **[Documentation](https://flotto.dev/docs)** &nbsp;·&nbsp; **[Release notes](https://flotto.dev/docs/release-notes)**

> [!NOTE]
> **Opening soon.** Flotto is in closed preview. The code opens to everyone at launch, under Apache-2.0. [Tell me at launch](https://flotto.dev/#self)

### What it does

- **[Ship firmware](https://flotto.dev/#firmware).** Rollouts at 10, 25, 50 and 100%. Pause or roll back at any step; a rollout stops itself after repeated failures.
- **[Onboard devices](https://flotto.dev/#onboarding).** Enroll with a token, the device's own key or a certificate. Claim codes, QR labels and Wi-Fi setup over Bluetooth.
- **[Read telemetry](https://flotto.dev/#telemetry).** Logs, metrics and events, per device or across the fleet, with Prometheus figures and a webhook.
- **[Send commands](https://flotto.dev/#commands).** Queued for each device, acknowledged, retried, and expired when you say.

### What opens at launch

| Repository | What it is |
| :-- | :-- |
| `flotto` | The server, web console and `flottoctl` |
| `flotto-zephyr` | Device client for Zephyr, with MCUboot |
| `flotto-esp-idf` | Device client for ESP-IDF |

### Build it with us

Contributors get the code before launch. Say you'd like to help when you [sign up on flotto.dev](https://flotto.dev/#self), or write to [hello@flotto.dev](mailto:hello@flotto.dev).

Would you rather not run a server? [flotto.io](https://flotto.io) will run Flotto for you; the waitlist is open.
