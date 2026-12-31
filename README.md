# Deck Config 2.1

Edit what each button of a 15-key Stream Deck does when it runs from a small USB adapter (Adafruit Feather RP2040 with USB Type A Host) instead of the Stream Deck app. Open the page in Chrome, Edge or Brave on a computer.

- `index.html`: the whole page. A downloaded copy works offline.
- `deck-adapter-2.1.uf2`: firmware 2.1 for the adapter. The update steps are in the page, under **Your Feather**. An adapter with no saved layout starts with the page's default one. SHA-256: `2f385e25784302dde3d9e60dc386ade0246d8ff4fa1399b016a8faf0eb36fb54`
- `v1/index.html`: the page before this one, for firmware 1.0. Online it's at [/v1/](https://chowdhuryaj.github.io/deck-config/v1/).

Your layout stays on the adapter, in this browser and in the files you save. The page sends nothing anywhere. Not made or endorsed by Elgato.

Offered without any warranty. Check what a button sends before you rely on it.

The firmware uses a USB id meant for testing, so it's for your own devices and not for ones you sell or hand out.

Icon and font licences are in `LICENCES.txt`.

## Open source in the firmware

Sending pictures in small packets follows the method of [DeckKit](https://github.com/jangellx/DeckKit) by Joe Angell.

TinyUSB, Copyright (c) 2018 hathach (tinyusb.org), and Pico-PIO-USB, Copyright (c) 2021 sekigon-gonnoc, under the MIT License:

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

Raspberry Pi Pico SDK:

Copyright 2020 (c) 2020 Raspberry Pi (Trading) Ltd.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the
following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following
   disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following
   disclaimer in the documentation and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its contributors may be used to endorse or promote products
   derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES,
INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY,
WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF
THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
