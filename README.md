# AMSR-E/2 Soil Moisture Uncertainty Estimation

This workflow estimates AMSR soil moisture observation error for data assimilation.

## Method

1. **Sparse Triple Collocation (TC)**  
   Uses AMSR, SMAP, and ISMN (2015–2023).  
   Only grid cells with ≥ 30 samples are retained.

2. **Machine Learning Gap Filling**  
   A Random Forest model predicts uncertainty over the full grid using:
   - AMSR statistics 
   - Latitude / longitude  
   - Distance to nearest TC grid cell  

Final output is a spatially continuous AMSR uncertainty map (NetCDF).

## Outputs

- Sparse TC uncertainty map  
- Full predicted uncertainty map  

## Notes

- TC assumes error independence and linear relationships.  
- Uncertainty is clipped to stabilize training.  
- Intended for use as observation error in data assimilation.
# AMSR_uncertainty
