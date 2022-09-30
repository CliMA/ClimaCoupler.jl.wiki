# Remapping Approach

## Background
We’ve tried two different approaches to implement remappings:
* Non-conservative clean_mask function applied after non-monotone remapping
  * Cuts off values outside of desired range
  * Advantages: fast, does not reduce spatial resolution
  * Disadvantages: does not conserve global total of quantity being remapped
* Conservative monotone remapping function
  * A monotone remapping has the quality that no new minima nor maxima are introduced (i.e. all weights used in the mapping are on [0,1])
  * Advantage: remapping is both conservative and monotone
  * Disadvantages: decreases spatial resolution, slower approach

TempestRemap has multiple functions that generate remappings. The currently-used function in ClimaCoupler is GenerateOfflineMap, and the alternative is GenerateTransposeMap. Note that GenerateTransposeMap reverses a previous remapping and can only map FV griddings to CGLL (not vice versa). Thus, to apply this function, a minimum of 2 and potentially 3 remappings must be applied, which is quite costly.

## Tests
To compare GenerateOfflineMap and GenerateTransposeMap, as well as monotone vs non-monotone remappings, we performed a number of remappings using the [seamask.nc](https://caltech.box.com/shared/static/vubmq84nhvbgdqayezguf3i1w6nqtwvu.ncc) dataset.

We find that at a spatial resolution of h_elem=6, monotone and non-monotone remappings produce qualitatively similar results when applying the map created by either GenerateOfflineMap or GenerateTransposeMap. However, at a spatial resolution of h_elem=4, the monotonicity has a substantial effect. This suggests that enforcing monotonicity of a mapping may be important at lower resolutions, but is not as essential for slightly higher resolutions.

## Main Takeaways
* Monotone remappings should be used when being applied to quantities where global conservation is important (i.e. for fluxes), but are not necessary for values where this is not required (i.e. for land cover) or when spatial resolution is sufficiently high.
* GenerateOfflineMap is the currently used method to create remappings in ClimaCoupler, and performs about as well as GenerateTransposeMap. In addition, it is easier to use as it doesn’t require a previous mapping, so we will continue to use it moving forward.

### Relevant Plots
#### Remapping using GenerateTransposeMap with h_elem = 4: monotone (left) vs non-monotone (right)
<p float="left">
  <img src="https://user-images.githubusercontent.com/51397186/193117606-fae01547-5ec4-4681-afaa-ce195e4a721e.png" width="400" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://user-images.githubusercontent.com/51397186/193349923-d4f7655f-073b-4d02-bdb8-f7cbe6279490.png" width="400" /> 
</p>

<br></br>

#### Remapping using GenerateTransposeMap with h_elem = 6: monotone (left) vs non-monotone (right)
<p float="left">
  <img src="https://user-images.githubusercontent.com/51397186/193349979-7868096a-b65a-4c20-911b-d89d9b156831.png" width="400" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://user-images.githubusercontent.com/51397186/193349994-770f6dd4-46ab-41f4-baa2-4a715e1c3dc3.png" width="400" /> 
</p>

<br></br>

#### Remapping using GenerateOfflineMap with h_elem = 4: monotone (left) vs non-monotone (right)
<p float="left">
  <img src="https://user-images.githubusercontent.com/51397186/193350060-18b29857-9791-4592-856a-f5752e65924c.png" width="400" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://user-images.githubusercontent.com/51397186/193350077-8d3e169d-fcc3-4a29-8540-36c54adac2da.png" width="400" /> 
</p>

<br></br>

#### Remapping using GenerateOfflineMap with h_elem = 6: monotone (left) vs non-monotone (right)
<p float="left">
  <img src="https://user-images.githubusercontent.com/51397186/193350101-548f8cb2-0184-4f50-9c89-5207a85ce12f.png" width="400" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://user-images.githubusercontent.com/51397186/193350136-5a5ab0a6-c3c5-411e-98d6-95cf95951560.png" width="400" /> 
</p>
