# bureauofobservation.com

The site of the Bureau of Observation, served by GitHub Pages under the custom domain in `CNAME`.

- `index.html`: the front page. A KATACHI specimen link that reaches it (links of builds before 0.9.0-dev.14 were made for
  `amxile.github.io/katachi/`, which GitHub sends to this domain) is sent on to `katachi/` with its fragment.
- `katachi/index.html`: the public page behind the QR code on the KATACHI OSCILLATOR. A specimen's shape travels in the link
  itself, after the `#`. The page rebuilds the sound on the phone, draws it as an X-Y oscilloscope would, plays it and saves it
  as WAV (48 kHz, 16 bit, 12 s, left channel X, right channel Y). Nothing is stored or sent: browsers do not send the part after
  `#` to the server. It is one built file from the KATACHI source (private); link format 1 is frozen.

(C) 2026 Jeffrey Lee. All rights reserved.
