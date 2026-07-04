# Stopwatch Web Application — Task 02 (Prodigy InfoTech Web Dev Internship)

This is my submission for Task 02 of the Prodigy InfoTech web development internship. The brief was to build a stopwatch that can start, pause, reset, and track lap times accurately.

## What it does

- **Start** begins the timer, counting up in minutes, seconds, and centiseconds.
- **Pause** freezes the timer without losing the elapsed time — clicking Start again (now labeled "Resume") continues from where it left off.
- **Reset** clears the timer back to `00:00.00` and wipes all recorded laps.
- **Lap** records the current time as a lap entry, with the newest lap always appearing at the top of the list.
- Buttons disable themselves contextually — e.g. you can't hit Pause or Lap before the timer has started.

## Tech used

- **HTML** for the stopwatch card structure (display, controls, lap list)
- **CSS** (internal, inside a `<style>` tag) for the glassmorphism card design and button styling
- **JavaScript** (internal, inside a `<script>` tag) for all the timing logic and lap tracking

Everything lives in one file — no external `.css` or `.js` links, so it's fully self-contained and runs by just opening `index.html`.

## How it's built

Instead of just incrementing a counter every interval (which drifts over time), the timer tracks a real `Date.now()` timestamp when Start is pressed and calculates elapsed time as a difference on every tick. This keeps the stopwatch accurate even if the browser tab throttles the interval slightly. Pausing just adds the current session's elapsed time into a running total and stops the interval, so Resume can pick up cleanly from the same total.

Lap times are calculated the same way — current total elapsed time at the moment the Lap button is clicked — and each one is rendered as a new element prepended to the lap list.

## Files
HTML + internal CSS + internal JS, all in one file
