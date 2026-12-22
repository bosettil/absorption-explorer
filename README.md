# Absorption explorer

Interactive McCabe–Thiele diagrams for a counter-current CO₂ absorber, made for the *Separation Process Technology* lectures (Energy and Process Systems Engineering, ETH Zürich).

- **[CO₂ into water](https://bosettil.github.io/absorption-explorer/water/)**: Lecture 1, physical absorption
- **[CO₂ into 30 wt% MEA](https://bosettil.github.io/absorption-explorer/amine/)**: Lectures 2 and 3, chemical absorption
- **[Vote questions](https://bosettil.github.io/absorption-explorer/quiz/)**: the in-class questions of Lecture 1 (`quiz/?q=1` to `?q=4`). Students pick an answer and hold up their phone: the screen turns the colour of their letter, so the lecturer sees the spread of the room. The answer opens on request. Nothing is sent or stored.
- **[Feedback](https://bosettil.github.io/absorption-explorer/feedback/?l=1)**: forwards to each lecture's anonymous feedback form. Paste the form links into `FORMS` at the top of `feedback/index.html`; the QR codes on the slides stay the same.

Each page is a single self-contained HTML file: it runs in any browser, also offline, with no installation.

## What the pages compute

Sliders set the CO₂ content of the gas, the absorber pressure and temperature, the CO₂ recovery, the solvent flow (as a multiple of the minimum) and the gas flow; the amine page adds the lean loading. The page then:

- draws the equilibrium curve and the operating line in loadings (Y = mol CO₂ per mol carrier gas, X = mol CO₂ per mol solvent, or per mol MEA);
- finds the minimum solvent flow from the pinch, wherever it sits;
- steps off the equilibrium stages from the top of the column;
- for water, compares the stage count with the Kremser equation;
- reports the solvent flow in t/h for the chosen gas flow.

## Models and assumptions

- **Water:** Henry's law, y p = x H, with the Henry constant of CO₂ from Sander (2015), *Atmos. Chem. Phys.* 15, 4399, corrected to temperature with its van 't Hoff coefficient. Pure water fed at the top.
- **30 wt% MEA:** the explicit equilibrium model of Gabrielsen et al. (2005), *Ind. Eng. Chem. Res.* 44, 3348, [doi:10.1021/ie048857i](https://doi.org/10.1021/ie048857i), in the form given by Wang et al. (2017), *Greenhouse Gases: Sci. Technol.*, [doi:10.1002/ghg.1727](https://doi.org/10.1002/ghg.1727): p_CO₂ [kPa] = K θ²/(1 − 2θ)², ln K = 30.96 − 10584/T − 7.187 θ x_MEA. Meant for loadings up to about 0.48.
- Both models are isothermal, with constant solvent and carrier-gas flows. The numbers are for teaching, not for design.

## Licence

MIT, see [LICENSE](LICENSE).
