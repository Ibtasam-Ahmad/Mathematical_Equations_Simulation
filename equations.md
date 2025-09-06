
## 🔷 1. **Lissajous Curve**

Already familiar, but for clarity:

$$
x(t) = A \sin(a t + \delta), \quad y(t) = B \sin(b t)
$$

* $A, B$: amplitudes
* $a, b$: frequencies
* $\delta$: phase shift

---

## 🔷 2. **Hypotrochoid (e.g., Spirograph)**

This curve traces a point attached to a circle rolling inside another circle:

$$
x(t) = (R - r) \cos(t) + d \cos\left(\frac{R - r}{r} t\right)
$$

$$
y(t) = (R - r) \sin(t) - d \sin\left(\frac{R - r}{r} t\right)
$$

* $R$: radius of the large fixed circle
* $r$: radius of the rolling circle
* $d$: distance from center of rolling circle to drawing point

---

## 🔷 3. **Epicycloid (rolling outside a circle)**

$$
x(t) = (R + r) \cos(t) - r \cos\left(\frac{R + r}{r} t\right)
$$

$$
y(t) = (R + r) \sin(t) - r \sin\left(\frac{R + r}{r} t\right)
$$

---

## 🔷 4. **Rose Curve (Rhodonea)**

These produce petal-like shapes:

$$
x(t) = \cos(k t) \cos(t)
$$

$$
y(t) = \cos(k t) \sin(t)
$$

Or in polar form:

$$
r(\theta) = \cos(k \theta)
$$

* If $k$ is rational, curve closes.
* If $k$ is odd, it has $k$ petals; if even, $2k$ petals.

---

## 🔷 5. **Circle**

Simple and useful as a baseline:

$$
x(t) = R \cos(t), \quad y(t) = R \sin(t)
$$

---

## 🔷 6. **Helix (3D)**

You can animate in 3D with this:

$$
x(t) = R \cos(t), \quad y(t) = R \sin(t), \quad z(t) = c t
$$

* Often used in 3D animations or physics simulations.

---

## 🔷 7. **Parametric Heart Curve**

Classic heart-shaped curve:

$$
x(t) = 16 \sin^3(t)
$$

$$
y(t) = 13 \cos(t) - 5 \cos(2t) - 2 \cos(3t) - \cos(4t)
$$

---

## 🔷 8. **Butterfly Curve**

Complex and beautiful:

$$
x(t) = \sin(t) \left(e^{\cos(t)} - 2 \cos(4t) - \sin^5\left(\frac{t}{12}\right)\right)
$$

$$
y(t) = \cos(t) \left(e^{\cos(t)} - 2 \cos(4t) - \sin^5\left(\frac{t}{12}\right)\right)
$$
