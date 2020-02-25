## Schematic of well-test:
![shut in test](https://user-images.githubusercontent.com/51282928/75114146-24217400-5686-11ea-96ad-3f7328ab223c.JPG)

The basis of well-test analysis is understanding of **single-phase-flow in porous media** concepts.

The **purposes** of well-test analysis are to determine **the following** by analyzing the **pressure-transient response**.
* Reservoir property, permeability `k`
* Skin factor `s`. Skin factor is the measure of how damaged the well is.
* Pressure drop `delta_ps` due to skin damage. 
* Reservoir size `re` and reservoir pore volume `vp` (from **constant-rate drawdown test** and **multirate buildup test**).
* Reservoir initial pressure `pi` (from **shut-in well test**)

## Types of Well-Test:
* **Constant-Rate Drawdown Test**: pressure declines as rate is constant
* **Multirate Drawdown Test**: pressure declines as rate changes
* **Constant-Pressure Flow Test**: rate changes
* **Constant-Rate Buildup Test (Infinite-acting analysis)**: flow is shut-in at time `t`, q=0, pressure builds up (opposite of **Constant-Rate Drawdown Test**), flow in infinite-acting condition
* **Multirate Buildup Test**: shut-in is preceded by multirate flow
* **Constant-Rate Buildup Test (Finite-acting analysis)**: flow is shut-in at time `t`, q=0, pressure builds up (opposite of **Constant-Rate Drawdown Test**), flow in finite-acting condition

## Basic Concept
![pressure transient response](https://user-images.githubusercontent.com/51282928/75114417-4d430400-5688-11ea-8caa-a927e7bed802.JPG)

The pressure-transient response is divided into 3 regions:
* **Early-time region (ETR)**: the wellbore-storage period (determined from **Horner plot** of **shut-in well test**, see Chapter 7.5)
* **Middle-time region (MTR)**: where well behaves **infinite-acting** (determined from **semilog plot**, see Chapter 7.2)
* **Late-time region (LTR)**: where well behaves **finite-acting**, reservoir boundary effects dominate (see Chapter 7.2)

[Useful reference](https://pet-oil.blogspot.com/2016/10/pressure-transient-analysis-in-drawdown.html)