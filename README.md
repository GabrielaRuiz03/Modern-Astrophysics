# Modern Astrophysics repository

This repository contains three computational projects in **Modern Astrophysics**: the appearance of the sky at relativistic speeds, the radiation and dust of the **interstellar medium**, and the location of neutral hydrogen in the Galaxy from its **21 cm emission**.


---

## 📋 Table of Contents
- [Projects](#-projects)
- [Physical Models](#-physical-models)
- [Parameters and Constants](#-parameters-and-constants)
- [Requirements and Installation](#-Requirements-and-Installation)
- [Project Structure](#-project-structure)
- [Notebook Workflow](#-notebook-workflow)

---

## 🔭 Projects

1. **Aberration and Doppler Effect:** what a traveller sees when leaving Earth towards Canis Major at up to $0.4c$.
2. **Radiation and Dust in the Interstellar Medium:** the Galactic radiation field, dust temperature and extinction, modeled from first principles.
3. **HI Spiral Arms:** galactocentric radius of neutral hydrogen for longitudes $142.2° \le l \le 147.3°$.

---

## 🌌 Physical Models

**Aberration and Doppler shift** ($\beta = v/c$, $\gamma = 1/\sqrt{1-\beta^2}$, unprimed: rest frame, primed: ship frame)

$$\cos\theta' = \frac{\cos\theta + \beta}{1 + \beta\cos\theta}, \qquad \lambda' = \frac{\lambda}{\gamma\,(1 + \beta\cos\theta)}$$

**Stellar flux with extinction and dust equilibrium temperature**

$$F = \sum_i \frac{L}{4\pi d_i^2}\,10^{-0.4\,a_\lambda d_i}, \qquad T_g = \left[\frac{F}{\sigma}\left(\frac{b}{2\pi a}\right)^{\beta_d}\right]^{1/(\beta_d+4)}$$

**Galactocentric radius from the line-of-sight velocity** (circular orbits, flat rotation curve)

$$R = R_\odot \frac{v_\odot \sin l}{v_{\text{LOS}} + v_\odot \sin l}$$

---

## 📏 Parameters and Constants

| Project | Quantity | Value |
| :--- | :--- | :--- |
| 1 | Ship velocity ($v$) | $0.1c$, $0.2c$, $0.3c$, $0.4c$ |
| 2 | Number of O-type stars | $5 \times 10^4$ |
| 2 | Galaxy radius | $36$ kpc |
| 2 | Stellar luminosity ($L$) | $10^{40}$ erg s⁻¹ |
| 2 | Stellar temperature | $4 \times 10^4$ K |
| 2 | Ultraviolet extinction ($a_\lambda$) | $3.5$ mag kpc⁻¹ |
| 2 | Dust grain radius ($a$) | $0.1 \mu $m |
| 2 | Dust emissivity index ($\beta_d$) | $1.45$ |
| 2 | Grain number density ($n_d$) | $3.5 \times 10^{-10}$ cm⁻³ |
| 3 | Sun's galactocentric radius ($R_\odot$) | $8$ kpc |
| 3 | Sun's orbital velocity ($v_\odot$) | $225$ km s⁻¹ |

---

## 🛠️ Requirements and Installation

Make sure you have Python 3 installed along with the required libraries.

### Main Dependencies
* **NumPy** & **Pandas**: Numerical data handling.
* **SciPy**: Optimization (`minimize`).
* **lmfit**: Gaussian fitting of the HI spectra.
* **Matplotlib**: Visualization.
* **Jupyter**: Running the notebooks.

```bash
pip install numpy pandas scipy lmfit matplotlib jupyter
```

---

## 📁 Project Structure

```
├── 01_aberration_doppler.ipynb    -- Relativistic aberration and Doppler effect
├── 02_ism_radiation_dust.ipynb    -- Radiation and dust in the interstellar medium
├── 03_hi_spiral_arms.ipynb        -- Spiral arms from HI 21 cm emission
├── cma_data.pdf                   -- Canis Major's coordinates (project 1)
├── vel.txt                        -- Line-of-sight velocities in m/s (project 3)
├── 21cmsurvey_full.txt            -- Longitudes (first row) and brightness temperatures (project 3)
└── README.md                      -- Project overview and documentation
```

---

## 📑 Notebook Workflow

### 1. Aberration and Doppler effect
1. **Data definition:** star coordinates (RA, Dec) and wavelengths, plus a wavelength-to-colour table.
2. **Aberration:** converting positions to unit vectors and transforming their angle to the velocity.
3. **Doppler shift:** computing the observed wavelengths and colours.
4. **Visualization:** comparing the sky at rest and in motion.

### 2. Interstellar medium
1. **Star distribution:** random O-type stars in a 2D disc.
2. **Radiation field:** flux and photon flux from the centre to the edge.
3. **Dust properties:** equilibrium temperature, extinction, optical depth and intensity.
4. **Extinction curve:** fitting the grain size distribution $dn/da \propto a^{-3.5}$.

### 3. HI spiral arms
1. **Data loading:** velocities, longitudes and brightness temperatures.
2. **Longitude-velocity map:** identifying the velocity windows.
3. **Gaussian fitting:** one fit per longitude, rejecting poor ones.
4. **Galactocentric radius:** computing $R$, with a band spanning $v_{\text{LOS}} \pm \sigma$ (velocity dispersion).

---

└── README.md            -- Project overview and documentation

