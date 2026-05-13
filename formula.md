# Formulas

---

## bandpass_filter

FFT-based rectangular bandpass. For each frequency bin k:

$$X_{filtered}[k] = \begin{cases} X[k] & \text{if } f_k \in [low\_hz,\ high\_hz] \\ 0 & \text{otherwise} \end{cases}$$

Steps:
1. `X = FFT(signal)`
2. `freqs = frequency of each bin`
3. `mask = (freqs >= low_hz) AND (freqs <= high_hz)`
4. `X_filtered = X * mask`
5. `output = IFFT(X_filtered, length = len(signal))`

---

## compute_snr_db

**Step 1** — power spectrum (magnitude squared per bin):

$$P[k] = |X[k]|^2$$

**Step 2** — split into signal band vs noise:

$$P_{signal} = \text{mean}\bigl(P[k] \text{ where } f_k \in [low\_hz,\ high\_hz]\bigr)$$

$$P_{noise}  = \text{mean}\bigl(P[k] \text{ where } f_k \notin [low\_hz,\ high\_hz]\bigr)$$

**Step 3** — SNR in dB:

$$SNR = 10 \cdot \log_{10}\!\left(\frac{P_{signal}}{P_{noise}}\right)$$

---

## Tip

Both functions need the same bin-masking pattern:

```
mask_in  = (freqs >= low_hz) & (freqs <= high_hz)   # inside band
mask_out = ~mask_in                                  # outside band
```
