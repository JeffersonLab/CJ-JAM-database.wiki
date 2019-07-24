Welcome to the CJ-database wiki!
（This page is adapted from the JAM-database)

For now some info in one page - will make it better later

***
# Data tables format

## Headers - generalities

### In general: 

* __Calculated columns__: prepend a `*` (star) sign if the column was calculated using info from original source

### Measurements:

The measured values are given by:

* __`value`__: the value of the measurement
* __`units`__: the units (e.g. `mb`, `fb`, ....)
  * If dimensionless, use `1`

### Error headers:

* __uncorrelated errors__: append **`_u`** to whatever name you like. 
  * _Example:_ `stat_u` is the uncorrelated statistical error; `syst_u` the uncorrelated systematic error
* __correlated errors__: append **`_c`** to whatever name you like. 
  * _Example:_ `norm_c` is the overall normalization error.
* __relative vs. absolute errors:__  Prepend a `%` sign if error expressed as percent of the quoted `value` of the observable; otherwise, error interpreted as absolute value.


# DIS

## Process characterization

A complete characterization of an unpolarized DIS cross section requires specification of the following information

* __`obs`__: the kind of observable (see below)
* __`target`__: the kind of target (proton, deuteron, ratios, heavier nuclei)
* __`lepton beam`__: the flavor and charge of the lepton beam
* __`current`__: the vector boson current (neutral or charged)
* ...and in principle also the lepton beam (e, mu, or tau) is needed, but unless one considers taus or nu_taus it is immaterial

## Kinematic variables

* __`X` or `x`:__ Bjorken x
* __`Q2` or `q2`:__ four momentum squared (GeV)
* __`Y` or `y`:__ invariant inelasticity
* __`Elab`__: Lab energy of the collision (GeV)

## Allowed values for each column

### `obs`

We follow the PDG conventions for structure functions.

* __`F2`__: F2 structure function
* __`FL`__: longitudinal FL
* __`R`__: for the longitudinal to transverse cross section ratio 
* __`sig_r`__: reduced DIS cross section (remove the coefficient in front of F2)

Note that ratios of structure functions or cross sections are indicated in the `target` column. _E.g._, a ratio of proton to deuteron cross sections woudl be indicated as `p/d` in that column. Here only the original cross section is indicated.


### __`target`__: 
* `p` for protons 
* `d` for per-nucleon deuteron target observables, i.e, 0.5*obs(d)
  * __Note:__ We may want however to use `N` for "nucleons", instead
* `p/d` for the proton/deuteron ratio, e.g., from NMC
* `n/d` for the neutron/deuteron ratio, e.g., from BONUS
* Nuclei can also be included in the future, e.g., 
  * `A_12_6` for 12Ca
  * `A_82_207` for 207Pb
  * attention: the Dueteron would be `A_2_1` --> so that in the current conventions `A_2_1 = 2*d` 

### __`lepton beam`__:

Combine a flavor and charge labels:
* flavors: `e`, `mu`, `tau`, `nu_e`, `nubar_e`, ... 
* charges: `plus`, `minus`, also nothing if unknown

Examples:
* `e_plus` for e+ beam 
* `mu_minus` for mu- beams
* `mu` if no charge is specified in the original paper (it means Q2 is low enough for gamma-Z interference to be negligible)


### __`current`__
  * `NC` = neutral current
  * `CC` = charged current
