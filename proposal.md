# After U Geminorum erupts, how long does its ultraviolet color remember the outburst?

In U Geminorum, a white dwarf accretes gas from a companion through a disk. After a dwarf-nova outburst, the visible system can look quiet while its white dwarf remains hot. Far-ultraviolet Hubble spectra have measured cooling after a long outburst. We ask a different, accessible question: can a sequence of near-UV colors trace the return to quiescence, and when does continuing accretion spoil that interpretation?

![Illustrative observing sequence and predicted signals; simulated data.](thumbnail.png)

## Trigger and observing sequence

Use U Gem as a single named target. Obtain two 30-minute quiescent reference visits on different nights before the trigger. Ask AAVSO observers to flag a rise at least two magnitudes above the recent quiescent median, confirmed by two independent observers or one calibrated time series. Use the optical maximum as day zero, revise its uncertainty once the full light curve is available, and activate for an outburst lasting at least seven days. Skip activation if there is no pre-outburst reference or if the source is still too bright for safe UV acquisition.

Request six 45-minute usable visits near days 10, 15, 25, 40, 60 and 90. Move the first visit later if optical decline or detector safety requires it, recording the actual delay. Two reference visits plus six science visits total 5.5 hours on target; add two 15-minute standard-star visits and budget overhead separately. Use a one-season trigger window. If no suitable outburst occurs, release the quiescent references and return unused visits. Ground observers can contribute on every clear night; filters and upper limits during gaps are valuable.

## Why spectral measurements matter

Integrate continuum-dominated windows provisionally at 205–215 and 285–295 nm. Define $C=F_{205-215}/F_{285-295}$ using **mean flux density per unit wavelength** in each window. A hotter continuum is typically bluer, but accretion light and blended emission can also change this ratio. Use archived spectra convolved to the LASP resolution to fix masks before examining the new time series. Also track the 280 nm Mg II region as an accretion/activity diagnostic. Do not infer a unique white-dwarf temperature from two bands.

## Count budget and systematic checks

Convolve archival UV fluxes in quiescence and decline with the calibrated effective area and detector response. Check orbital visibility and bright-source limits at each epoch, including local spectral peaks. Require a fractional color uncertainty at or below 3% per useful visit in both bright and faint states after background subtraction. With equally populated independent bands, a photon-limited 3% color requires at least 2,223 net photons per band; the actual requirement is higher with background and calibration noise. Simulate whether a 15% early-to-late color difference can be distinguished at three sigma using the planned windows and the repeatability measured on the reference visits. If the blue band is too faint, widen only within clean calibrated wavelengths and repeat the simulation before triggering.

Track centroid, wavelength solution, background, exposure live time and spectral response. Compare the two quiet visits to measure orbit-to-orbit scatter. Seek similar binary phases across epochs where practical; use short subintegrations to quantify flickering and flag dips. If the standard star exhibits the same color drift, report the instrumental trend and suspend the cooling interpretation.

## Outcomes and reusable data

Compare a constant-color model with a decline toward the measured quiescent color. Estimate the day when the color first returns within the reference uncertainty and remains there at the next visit. If observations bracket rather than resolve that return, report the two bracketing dates. Test whether a bluer continuum is accompanied by weak flickering and stable line contrast as expected for a smoother photospheric component. Blue changes correlated with strong flickering or Mg II changes favor continued accretion as a contaminant. A color curve alone cannot separate all components.

Release calibrated epoch spectra, color ratios and covariance, timing/quality masks, an optical trigger chronology, and scripts reproducing the constant-versus-decline comparison. Report a late lower bound on the recovery time if the final epoch is still blue, or an upper bound on any near-UV color excess if no evolution is detected.

## Sky position

The map marks U Geminorum at ICRS right ascension 118.771802° and declination +22.001401° (catalog position at epoch J2000.0). The accreting binary is unresolved at this pointing. [SIMBAD catalog position](https://simbad.cds.unistra.fr/simbad/sim-id?Ident=U+Gem)

## Scientific starting points

- [HST/COS observations of U Gem after a wide outburst](https://doi.org/10.3847/1538-4357/aa9616)
- [Earlier comparison of white-dwarf cooling after different U Gem outbursts](https://ntrs.nasa.gov/citations/19950063726)
- [AAVSO International Database for optical monitoring](https://www.aavso.org/aavso-international-database)
