# Carrier Phase Synchronisation

For QAM and PSK, the Rx LO is not phase and frequency aligned with the 
carrier of the incoming signal
A phase offset arises due to the following factors
- Tx time reference
- Rx time reference
- Overall channel impulse response
-Propagation delay from the Tx to the Rx


## System Parameters

- Symbol rate: $1/T_M$
- Rx sample rate: $1/T_S$
- $L$ samples/symbol, $T_S = T_M / L$
- Matched filter output: $z(mT_M)$

<img src="Carrier_Phase_sync/figs/QAM_TxRx.png" alt="Architecture of QAM Transmitter and Receiver" width="250" align="right"/>

The basic Flowgraph is based on this idea here.

## Effect of Carrier Phase Offset

##  Matched Filter Output with Carrier Phase Offset

When there's a carrier phase offset \( \theta_\Delta \) between the transmitter and receiver oscillators, the matched filter output becomes:
$$
\[
z_I(mT_M) = a_I[m] \cos \theta_\Delta - a_Q[m] \sin \theta_\Delta
\]
\[
z_Q(mT_M) = a_Q[m] \cos \theta_\Delta + a_I[m] \sin \theta_\Delta
\]
$$
This represents a **2D rotation** of the symbol vector \( a[m] \) in the IQ plane by an angle \( \theta_\Delta \).

In polar form:
$$
\[
|z(mT_M)| = \sqrt{a_I^2[m] + a_Q^2[m]}
\]
\[
\angle z(mT_M) = \angle a[m] + \theta_\Delta
\]
$$

# Fundamental Problem of Synchronisation

At the receiver, the signal phase consists of two components:

- **Modulating data phase** (varies at symbol rate)
- **Unknown phase offset** \( \theta_\Delta \) due to oscillator mismatch

The matched filter output has the form:
$$
\[
\angle z(mT_M) = \angle a[m] + \theta_\Delta
\]
$$
This is problematic because:
- \( \angle a[m] \) changes every symbol (e.g., QPSK: \(0^\circ, 90^\circ, 180^\circ, 270^\circ\))
- So a standard PLL **cannot lock** unless we remove or cancel the effect of \( \angle a[m] \)

---

### QPSK Signal Expression
$$
\[
s(t) = \sum_m \sqrt{a_I^2[m] + a_Q^2[m]} \cdot p(t - mT_M) \cdot \sqrt{2} \cos\left(2\pi F_c t + \tan^{-1} \left( \frac{a_Q[m]}{a_I[m]} \right) \right)
\]
$$
- Here, data is embedded in the **carrier phase**
- Any mismatch in Tx/Rx oscillator phase appears as an additional constant offset \( \theta_\Delta \)

---
In QPSK, the phase of the signal can suddenly jump by:

- \( 0^\circ \)
- \( \pm90^\circ \)
- \( 180^\circ \)

at each symbol boundary due to the modulating data. These abrupt phase changes are caused by:
$$
\[
\tan^{-1} \left( \frac{a_Q[m]}{a_I[m]} \right)
\]
$$
used in the QPSK signal expression.

<img src="Carrier_Phase_sync/figs/sync_effect.png" alt="Phase jumps due to modulation" width="400" align="center"/>

Because of these **sudden jumps**, a simple PLL can't maintain lock—it loses track every time the data changes phase.

