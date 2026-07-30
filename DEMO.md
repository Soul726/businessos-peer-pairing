# BusinessOS Peer Pairing — Local Demo

5-step walkthrough to show someone the $297 pilot offer without host/payment wiring.

## Paths

| | |
|---|---|
| Local file | `/Users/tameraltaher/BusinessOS1/index.html` |
| Repo | `/Users/tameraltaher/BusinessOS1` |
| Bonus Pages URL | https://soul726.github.io/businessos-peer-pairing/ |
| Checkout | `#checkout` — labeled **Demo — payment link later** |
| Waitlist | Formspree placeholder — labeled **Demo — wire Formspree later** |

## Walkthrough

1. **Open the page**  
   Either double-click `index.html`, or from the repo run:
   ```bash
   cd /Users/tameraltaher/BusinessOS1 && python3 -m http.server 8765
   ```
   Then open http://localhost:8765/  
   (Or use the Pages URL above if you want the hosted bonus.)

2. **Hero (first viewport)**  
   Show **BusinessOS**, the Peer Pairing line, and the two-minds bus visual. Point at the CTAs: pilot → checkout section, waitlist → form.

3. **Scroll the story**  
   Problem → What you get → How it works (Mind 0 / A / B). Pitch: two independent Cursor minds on one bus, not subagents.

4. **Checkout demo**  
   Jump to `#checkout`. Price is **$297** one-time pilot. Button reads **Demo — payment link later** and stays on `#checkout` until Stripe/Lemon Squeezy is swapped in.

5. **Waitlist demo**  
   Jump to `#waitlist`. Submit shows the demo/mailto path; button reads **Demo — wire Formspree later**. No server store in this phase.

## Later (human reconnect)

- Replace `#checkout` with real `PAYMENT_LINK`.
- Replace Formspree `action` with a real endpoint.
- Keep copy; only swap URLs.
