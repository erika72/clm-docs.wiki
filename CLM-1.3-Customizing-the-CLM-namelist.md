Once a case is **cesm_setup**, we can then customize the case further, by editing the run-time namelist for CLM. First let's list the definition of each namelist item and their valid values, and then we'll list the default values for them. Next for some of the most used or tricky namelist items we'll give examples of their use, and give you example namelists that highlight these features.

-----------------------------------------------------
Definition of Namelist items and their default values
-----------------------------------------------------

Here we point to you where you can find the definition of each namelist item and separately the default values for them. The default values may change depending on the resolution, land-mask, simulation-year and other attributes. Both of these files are viewable in your web browser, and then expand each in turn.

1. `Definition of Namelists Relevant for CLM4.5 <CLM-URL>`_

2. `Default values of each CLM4.0 Namelist Item <CLM-URL>`_

3. `Default values of each CLM4.5 Namelist Item <CLM-URL>`_

List of fields that can be added to your output history files by namelist
-------------------------------------------------------------------------

One set of the namelist items allows you to add fields to the output history files: ``hist_fincl1``, ``hist_fincl2``, ``hist_fincl3``, ``hist_fincl4``, ``hist_fincl5``, and ``hist_fincl6``. The following links for `CLM4.0 History Fields <CLM-URL>`_ and `CLM4.5 History Fields <CLM-URL>`_ documents all of the history fields available and gives the long-name and units for each. The table below lists all the CLM4.5 history fields.

Definition of CLM history variables
-----------------------------------

Included in the table are the following pieces of information:

- Variable name.

- Long name description.

- units

Table 1-3. CLM History Fields
-----------------------------

Name	Long-name	Units
A10TMIN	10-day running mean of min 2-m temperature	K
A5TMIN	5-day running mean of min 2-m temperature	K
ACTUAL_IMMOB	actual N immobilization	gN/m^2/s
ACTUAL_IMMOB_NH4	immobilization of NH4	gN/m^3/s
ACTUAL_IMMOB_NO3	immobilization of NO3	gN/m^3/s
AGDD	growing degree-days base 5C	K
AGNPP	aboveground NPP	gC/m^2/s
ALBD	surface albedo (direct)	proportion
ALBGRD	ground albedo (direct)	proportion
ALBGRI	ground albedo (indirect)	proportion
ALBI	surface albedo (indirect)	proportion
ALLOC_PNOW	fraction of current allocation to display as new growth	proportion
ALPHA	alpha coefficient for VOC calc	non
ALPHAPSNSHA	shaded c13 fractionation	proportion
ALPHAPSNSUN	sunlit c13 fractionation	proportion
ALT	current active layer thickness	m
ALTMAX	maximum annual active layer thickness	m
ALTMAX_LASTYEAR	maximum prior year active layer thickness	m
ANNAVG_FINRW	annual average respiration-weighted FINUNDATED	unitless
ANNAVG_T2M	annual average 2m air temperature	K
ANNMAX_RETRANSN	annual max of retranslocated N pool	gN/m^2
ANNSUM_COUNTER	seconds since last annual accumulator turnover	s
ANNSUM_NPP	annual sum of NPP	gC/m^2/yr
ANNSUM_POTENTIAL_GPP	annual sum of potential GPP	gN/m^2/yr
AR	autotrophic respiration (MR + GR)	gC/m^2/s
AVAILC	C flux available for allocation	gC/m^2/s
AVAIL_RETRANSN	N flux available from retranslocation pool	gN/m^2/s
BAF_CROP	timestep fractional area burned for crop	proportion
BAF_PEATF	timestep fractional area burned in peatland	proportion
BCDEP	total BC deposition (dry+wet) from atmosphere	kg/m^2/s
BETA	coefficient of convective velocity	none
BGLFR	background litterfall rate	1/s
BGNPP	belowground NPP	gC/m^2/s
BGTR	background transfer growth rate	1/s
BTRAN	transpiration beta factor	unitless
BUILDHEAT	heat flux from urban building interior to walls and roof	W/m^2
C13CWDC_TO_LITR2C	decomp of coarse woody debris C to litter 2 C	gC13/m^2/s
C13CWDC_TO_LITR2C_vr	decomp of coarse woody debris C to litter 2 C	gC13/m^3/s
C13CWDC_TO_LITR3C	decomp of coarse woody debris C to litter 3 C	gC13/m^2/s
C13CWDC_TO_LITR3C_vr	decomp of coarse woody debris C to litter 3 C	gC13/m^3/s
C13LITR1C_TO_SOIL1C	decomp of litter 1 C to soil 1 C	gC13/m^2/s
C13LITR1C_TO_SOIL1C_vr	decomp of litter 1 C to soil 1 C	gC13/m^3/s
C13LITR1_HR_S1	Het. Resp. from litter 1	gC13/m^2/s
C13LITR1_HR_S1_vr	Het. Resp. from litter 1	gC13/m^3/s
C13LITR2C_TO_SOIL1C	decomp of litter 2 C to soil 1 C	gC13/m^2/s
C13LITR2C_TO_SOIL1C_vr	decomp of litter 2 C to soil 1 C	gC13/m^3/s
C13LITR2C_TO_SOIL2C	decomp of litter 2 C to soil 2 C	gC13/m^2/s
C13LITR2C_TO_SOIL2C_vr	decomp of litter 2 C to soil 2 C	gC13/m^3/s
C13LITR2_HR_S1	Het. Resp. from litter 2	gC13/m^2/s
C13LITR2_HR_S1_vr	Het. Resp. from litter 2	gC13/m^3/s
C13LITR2_HR_S2	Het. Resp. from litter 2	gC13/m^2/s
C13LITR2_HR_S2_vr	Het. Resp. from litter 2	gC13/m^3/s
C13LITR3C_TO_SOIL2C	decomp of litter 3 C to soil 2 C	gC13/m^2/s
C13LITR3C_TO_SOIL2C_vr	decomp of litter 3 C to soil 2 C	gC13/m^3/s
C13LITR3C_TO_SOIL3C	decomp of litter 3 C to soil 3 C	gC13/m^2/s
C13LITR3C_TO_SOIL3C_vr	decomp of litter 3 C to soil 3 C	gC13/m^3/s
C13LITR3_HR_S2	Het. Resp. from litter 3	gC13/m^2/s
C13LITR3_HR_S2_vr	Het. Resp. from litter 3	gC13/m^3/s
C13LITR3_HR_S3	Het. Resp. from litter 3	gC13/m^2/s
C13LITR3_HR_S3_vr	Het. Resp. from litter 3	gC13/m^3/s
C13SOIL1C_TO_SOIL2C	decomp of soil 1 C to soil 2 C	gC13/m^2/s
C13SOIL1C_TO_SOIL2C_vr	decomp of soil 1 C to soil 2 C	gC13/m^3/s
C13SOIL1C_TO_SOIL3C	decomp of soil 1 C to soil 3 C	gC13/m^2/s
C13SOIL1C_TO_SOIL3C_vr	decomp of soil 1 C to soil 3 C	gC13/m^3/s
C13SOIL1_HR_S2	Het. Resp. from soil 1	gC13/m^2/s
C13SOIL1_HR_S2_vr	Het. Resp. from soil 1	gC13/m^3/s
C13SOIL1_HR_S3	Het. Resp. from soil 1	gC13/m^2/s
C13SOIL1_HR_S3_vr	Het. Resp. from soil 1	gC13/m^3/s
C13SOIL2C_TO_SOIL1C	decomp of soil 2 C to soil 1 C	gC13/m^2/s
C13SOIL2C_TO_SOIL1C_vr	decomp of soil 2 C to soil 1 C	gC13/m^3/s
C13SOIL2C_TO_SOIL3C	decomp of soil 2 C to soil 3 C	gC13/m^2/s
C13SOIL2C_TO_SOIL3C_vr	decomp of soil 2 C to soil 3 C	gC13/m^3/s
C13SOIL2_HR_S1	Het. Resp. from soil 2	gC13/m^2/s
C13SOIL2_HR_S1_vr	Het. Resp. from soil 2	gC13/m^3/s
C13SOIL2_HR_S3	Het. Resp. from soil 2	gC13/m^2/s
C13SOIL2_HR_S3_vr	Het. Resp. from soil 2	gC13/m^3/s
C13SOIL3C_TO_SOIL1C	decomp of soil 3 C to soil 1 C	gC13/m^2/s
C13SOIL3C_TO_SOIL1C_vr	decomp of soil 3 C to soil 1 C	gC13/m^3/s
C13SOIL3C_TO_SOIL4C	decomp of soil 3 C to soil 4 C	gC13/m^2/s
C13SOIL3C_TO_SOIL4C_vr	decomp of soil 3 C to soil 4 C	gC13/m^3/s
C13SOIL3_HR_S1	Het. Resp. from soil 3	gC13/m^2/s
C13SOIL3_HR_S1_vr	Het. Resp. from soil 3	gC13/m^3/s
C13SOIL3_HR_S4	Het. Resp. from soil 3	gC13/m^2/s
C13SOIL3_HR_S4_vr	Het. Resp. from soil 3	gC13/m^3/s
C13SOIL4_HR_atm	Het. Resp. from soil 4	gC13/m^2/s
C13SOIL4_HR_atm_vr	Het. Resp. from soil 4	gC13/m^3/s
C13_AGNPP	C13 aboveground NPP	gC13/m^2/s
C13_AR	C13 autotrophic respiration (MR + GR)	gC13/m^2/s
C13_BGNPP	C13 belowground NPP	gC13/m^2/s
C13_COL_CTRUNC	C13 column-level sink for C truncation	gC13/m^2
C13_COL_FIRE_CLOSS	C13 total column-level fire C loss	gC13/m^2/s
C13_CPOOL	C13 temporary photosynthate C pool	gC13/m^2
C13_CPOOL_DEADCROOT_GR	C13 dead coarse root growth respiration	gC13/m^2/s
C13_CPOOL_DEADCROOT_STORAGE_GR	C13 dead coarse root growth respiration to storage	gC13/m^2/s
C13_CPOOL_DEADSTEM_GR	C13 dead stem growth respiration	gC13/m^2/s
C13_CPOOL_DEADSTEM_STORAGE_GR	C13 dead stem growth respiration to storage	gC13/m^2/s
C13_CPOOL_FROOT_GR	C13 fine root growth respiration	gC13/m^2/s
C13_CPOOL_FROOT_STORAGE_GR	C13 fine root growth respiration to storage	gC13/m^2/s
C13_CPOOL_LEAF_GR	C13 leaf growth respiration	gC13/m^2/s
C13_CPOOL_LEAF_STORAGE_GR	C13 leaf growth respiration to storage	gC13/m^2/s
C13_CPOOL_LIVECROOT_GR	C13 live coarse root growth respiration	gC13/m^2/s
C13_CPOOL_LIVECROOT_STORAGE_GR	C13 live coarse root growth respiration to storage	gC13/m^2/s
C13_CPOOL_LIVESTEM_GR	C13 live stem growth respiration	gC13/m^2/s
C13_CPOOL_LIVESTEM_STORAGE_GR	C13 live stem growth respiration to storage	gC13/m^2/s
C13_CPOOL_TO_DEADCROOTC	C13 allocation to dead coarse root C	gC13/m^2/s
C13_CPOOL_TO_DEADCROOTC_STORAGE	C13 allocation to dead coarse root C storage	gC13/m^2/s
C13_CPOOL_TO_DEADSTEMC	C13 allocation to dead stem C	gC13/m^2/s
C13_CPOOL_TO_DEADSTEMC_STORAGE	C13 allocation to dead stem C storage	gC13/m^2/s
C13_CPOOL_TO_FROOTC	C13 allocation to fine root C	gC13/m^2/s
C13_CPOOL_TO_FROOTC_STORAGE	C13 allocation to fine root C storage	gC13/m^2/s
C13_CPOOL_TO_GRESP_STORAGE	C13 allocation to growth respiration storage	gC13/m^2/s
C13_CPOOL_TO_LEAFC	C13 allocation to leaf C	gC13/m^2/s
C13_CPOOL_TO_LEAFC_STORAGE	C13 allocation to leaf C storage	gC13/m^2/s
C13_CPOOL_TO_LIVECROOTC	C13 allocation to live coarse root C	gC13/m^2/s
C13_CPOOL_TO_LIVECROOTC_STORAGE	C13 allocation to live coarse root C storage	gC13/m^2/s
C13_CPOOL_TO_LIVESTEMC	C13 allocation to live stem C	gC13/m^2/s
C13_CPOOL_TO_LIVESTEMC_STORAGE	C13 allocation to live stem C storage	gC13/m^2/s
C13_CURRENT_GR	C13 growth resp for new growth displayed in this timestep	gC13/m^2/s
C13_CWDC	C13 coarse woody debris C	gC13/m^2
C13_CWDC_vr	C13 coarse woody debris C (vertically resolved)	gC13m^3
C13_DEADCROOTC	C13 dead coarse root C	gC13/m^2
C13_DEADCROOTC_STORAGE	C13 dead coarse root C storage	gC13/m^2
C13_DEADCROOTC_STORAGE_TO_XFER	C13 dead coarse root C shift storage to transfer	gC13/m^2/s
C13_DEADCROOTC_XFER	C13 dead coarse root C transfer	gC13/m^2
C13_DEADCROOTC_XFER_TO_DEADCROOTC	C13 dead coarse root C growth from storage	gC13/m^2/s
C13_DEADSTEMC	C13 dead stem C	gC13/m^2
C13_DEADSTEMC_STORAGE	C13 dead stem C storage	gC13/m^2
C13_DEADSTEMC_STORAGE_TO_XFER	C13 dead stem C shift storage to transfer	gC13/m^2/s
C13_DEADSTEMC_XFER	C13 dead stem C transfer	gC13/m^2
C13_DEADSTEMC_XFER_TO_DEADSTEMC	C13 dead stem C growth from storage	gC13/m^2/s
C13_DISPVEGC	C13 displayed veg carbon, excluding storage and cpool	gC13/m^2
C13_DWT_CLOSS	C13 total carbon loss from land cover conversion	gC13/m^2/s
C13_DWT_CONV_CFLUX	C13 conversion C flux (immediate loss to atm)	gC13/m^2/s
C13_DWT_DEADCROOTC_TO_CWDC	C13 dead coarse root to CWD due to landcover change	gC13/m^2/s
C13_DWT_FROOTC_TO_LITR_CEL_C	C13 fine root to litter due to landcover change	gC13/m^2/s
C13_DWT_FROOTC_TO_LITR_LIG_C	C13 fine root to litter due to landcover change	gC13/m^2/s
C13_DWT_FROOTC_TO_LITR_MET_C	C13 fine root to litter due to landcover change	gC13/m^2/s
C13_DWT_LIVECROOTC_TO_CWDC	C13 live coarse root to CWD due to landcover change	gC13/m^2/s
C13_DWT_PROD100C_GAIN	C13 addition to 100-yr wood product pool	gC13/m^2/s
C13_DWT_PROD10C_GAIN	C13 addition to 10-yr wood product pool	gC13/m^2/s
C13_DWT_SEEDC_TO_DEADSTEM	C13 seed source to PFT-level deadstem	gC13/m^2/s
C13_DWT_SEEDC_TO_LEAF	C13 seed source to PFT-level leaf	gC13/m^2/s
C13_ER	C13 total ecosystem respiration, autotrophic + heterotrophic	gC13/m^2/s
C13_FROOTC	C13 fine root C	gC13/m^2
C13_FROOTC_STORAGE	C13 fine root C storage	gC13/m^2
C13_FROOTC_STORAGE_TO_XFER	C13 fine root C shift storage to transfer	gC13/m^2/s
C13_FROOTC_TO_LITTER	C13 fine root C litterfall	gC13/m^2/s
C13_FROOTC_XFER	C13 fine root C transfer	gC13/m^2
C13_FROOTC_XFER_TO_FROOTC	C13 fine root C growth from storage	gC13/m^2/s
C13_FROOT_MR	C13 fine root maintenance respiration	gC13/m^2/s
C13_GPP	C13 gross primary production	gC13/m^2/s
C13_GR	C13 total growth respiration	gC13/m^2/s
C13_GRESP_STORAGE	C13 growth respiration storage	gC13/m^2
C13_GRESP_STORAGE_TO_XFER	C13 growth respiration shift storage to transfer	gC13/m^2/s
C13_GRESP_XFER	C13 growth respiration transfer	gC13/m^2
C13_HR	C13 total heterotrophic respiration	gC13/m^2/s
C13_LEAFC	C13 leaf C	gC13/m^2
C13_LEAFC_STORAGE	C13 leaf C storage	gC13/m^2
C13_LEAFC_STORAGE_TO_XFER	C13 leaf C shift storage to transfer	gC13/m^2/s
C13_LEAFC_TO_LITTER	C13 leaf C litterfall	gC13/m^2/s
C13_LEAFC_XFER	C13 leaf C transfer	gC13/m^2
C13_LEAFC_XFER_TO_LEAFC	C13 leaf C growth from storage	gC13/m^2/s
C13_LEAF_MR	C13 leaf maintenance respiration	gC13/m^2/s
C13_LITFALL	C13 litterfall (leaves and fine roots)	gC13/m^2/s
C13_LITFIRE	C13 litter fire losses	gC13/m^2/s
C13_LITHR	C13 fine root C litterfall to litter 3 C	gC13/m^2/s
C13_LITR1C	C13 litter 1 C	gC13/m^2
C13_LITR1C_vr	C13 litter 1 C (vertically resolved)	gC13m^3
C13_LITR2C	C13 litter 2 C	gC13/m^2
C13_LITR2C_vr	C13 litter 2 C (vertically resolved)	gC13m^3
C13_LITR3C	C13 litter 3 C	gC13/m^2
C13_LITR3C_vr	C13 litter 3 C (vertically resolved)	gC13m^3
C13_LIVECROOTC	C13 live coarse root C	gC13/m^2
C13_LIVECROOTC_STORAGE	C13 live coarse root C storage	gC13/m^2
C13_LIVECROOTC_STORAGE_TO_XFER	C13 live coarse root C shift storage to transfer	gC13/m^2/s
C13_LIVECROOTC_TO_DEADCROOTC	C13 live coarse root C turnover	gC13/m^2/s
C13_LIVECROOTC_XFER	C13 live coarse root C transfer	gC13/m^2
C13_LIVECROOTC_XFER_TO_LIVECROOTC	C13 live coarse root C growth from storage	gC13/m^2/s
C13_LIVECROOT_MR	C13 live coarse root maintenance respiration	gC13/m^2/s
C13_LIVESTEMC	C13 live stem C	gC13/m^2
C13_LIVESTEMC_STORAGE	C13 live stem C storage	gC13/m^2
C13_LIVESTEMC_STORAGE_TO_XFER	C13 live stem C shift storage to transfer	gC13/m^2/s
C13_LIVESTEMC_TO_DEADSTEMC	C13 live stem C turnover	gC13/m^2/s
C13_LIVESTEMC_XFER	C13 live stem C transfer	gC13/m^2
C13_LIVESTEMC_XFER_TO_LIVESTEMC	C13 live stem C growth from storage	gC13/m^2/s
C13_LIVESTEM_MR	C13 live stem maintenance respiration	gC13/m^2/s
C13_MR	C13 maintenance respiration	gC13/m^2/s
C13_M_CWDC_TO_FIRE	C13	gC13/m^2
C13_M_CWDC_TO_FIRE_vr	C13	gC13/m^3
C13_M_DEADCROOTC_STORAGE_TO_FIRE	C13 dead coarse root C storage fire loss	gC13/m^2/s
C13_M_DEADCROOTC_STORAGE_TO_LITTER	C13 dead coarse root C storage mortality	gC13/m^2/s
C13_M_DEADCROOTC_TO_FIRE	C13 dead coarse root C fire loss	gC13/m^2/s
C13_M_DEADCROOTC_TO_LITTER	C13 dead coarse root C mortality	gC13/m^2/s
C13_M_DEADCROOTC_TO_LITTER_FIRE	C13 dead coarse root C fire mortality to litter	gC13/m^2/s
C13_M_DEADCROOTC_XFER_TO_FIRE	C13 dead coarse root C transfer fire loss	gC13/m^2/s
C13_M_DEADCROOTC_XFER_TO_LITTER	C13 dead coarse root C transfer mortality	gC13/m^2/s
C13_M_DEADSTEMC_STORAGE_TO_FIRE	C13 dead stem C storage fire loss	gC13/m^2/s
C13_M_DEADSTEMC_STORAGE_TO_LITTER	C13 dead stem C storage mortality	gC13/m^2/s
C13_M_DEADSTEMC_TO_FIRE	C13 dead stem C fire loss	gC13/m^2/s
C13_M_DEADSTEMC_TO_LITTER	C13 dead stem C mortality	gC13/m^2/s
C13_M_DEADSTEMC_TO_LITTER_FIRE	C13 dead stem C fire mortality to litter	gC13/m^2/s
C13_M_DEADSTEMC_XFER_TO_FIRE	C13 dead stem C transfer fire loss	gC13/m^2/s
C13_M_DEADSTEMC_XFER_TO_LITTER	C13 dead stem C transfer mortality	gC13/m^2/s
C13_M_FROOTC_STORAGE_TO_FIRE	C13 fine root C storage fire loss	gC13/m^2/s
C13_M_FROOTC_STORAGE_TO_LITTER	C13 fine root C storage mortality	gC13/m^2/s
C13_M_FROOTC_TO_FIRE	C13 fine root C fire loss	gC13/m^2/s
C13_M_FROOTC_TO_LITTER	C13 fine root C mortality	gC13/m^2/s
C13_M_FROOTC_XFER_TO_FIRE	C13 fine root C transfer fire loss	gC13/m^2/s
C13_M_FROOTC_XFER_TO_LITTER	C13 fine root C transfer mortality	gC13/m^2/s
C13_M_GRESP_STORAGE_TO_FIRE	C13 growth respiration storage fire loss	gC13/m^2/s
C13_M_GRESP_STORAGE_TO_LITTER	C13 growth respiration storage mortality	gC13/m^2/s
C13_M_GRESP_XFER_TO_FIRE	C13 growth respiration transfer fire loss	gC13/m^2/s
C13_M_GRESP_XFER_TO_LITTER	C13 growth respiration transfer mortality	gC13/m^2/s
C13_M_LEAFC_STORAGE_TO_FIRE	C13 leaf C storage fire loss	gC13/m^2/s
C13_M_LEAFC_STORAGE_TO_LITTER	C13 leaf C storage mortality	gC13/m^2/s
C13_M_LEAFC_TO_FIRE	C13 leaf C fire loss	gC13/m^2/s
C13_M_LEAFC_TO_LITTER	C13 leaf C mortality	gC13/m^2/s
C13_M_LEAFC_XFER_TO_FIRE	C13 leaf C transfer fire loss	gC13/m^2/s
C13_M_LEAFC_XFER_TO_LITTER	C13 leaf C transfer mortality	gC13/m^2/s
C13_M_LITR1C_TO_FIRE	C13	gC13/m^2
C13_M_LITR1C_TO_FIRE_vr	C13	gC13/m^3
C13_M_LITR2C_TO_FIRE	C13	gC13/m^2
C13_M_LITR2C_TO_FIRE_vr	C13	gC13/m^3
C13_M_LITR3C_TO_FIRE	C13	gC13/m^2
C13_M_LITR3C_TO_FIRE_vr	C13	gC13/m^3
C13_M_LIVECROOTC_STORAGE_TO_FIRE	C13 live coarse root C storage fire loss	gC13/m^2/s
C13_M_LIVECROOTC_STORAGE_TO_LITTER	C13 live coarse root C storage mortality	gC13/m^2/s
C13_M_LIVECROOTC_TO_FIRE	C13 live coarse root C fire loss	gC13/m^2/s
C13_M_LIVECROOTC_TO_LITTER	C13 live coarse root C mortality	gC13/m^2/s
C13_M_LIVECROOTC_XFER_TO_FIRE	C13 live coarse root C transfer fire loss	gC13/m^2/s
C13_M_LIVECROOTC_XFER_TO_LITTER	C13 live coarse root C transfer mortality	gC13/m^2/s
C13_M_LIVESTEMC_STORAGE_TO_FIRE	C13 live stem C storage fire loss	gC13/m^2/s
C13_M_LIVESTEMC_STORAGE_TO_LITTER	C13 live stem C storage mortality	gC13/m^2/s
C13_M_LIVESTEMC_TO_FIRE	C13 live stem C fire loss	gC13/m^2/s
C13_M_LIVESTEMC_TO_LITTER	C13 live stem C mortality	gC13/m^2/s
C13_M_LIVESTEMC_XFER_TO_FIRE	C13 live stem C transfer fire loss	gC13/m^2/s
C13_M_LIVESTEMC_XFER_TO_LITTER	C13 live stem C transfer mortality	gC13/m^2/s
C13_NEE	C13 net ecosystem exchange of carbon, includes fire flux, positive for source	gC13/m^2/s
C13_NEP	C13 net ecosystem production, excludes fire flux, positive for sink	gC13/m^2/s
C13_NPP	C13 net primary production	gC13/m^2/s
C13_PFT_CTRUNC	C13 pft-level sink for C truncation	gC13/m^2
C13_PFT_FIRE_CLOSS	C13 total pft-level fire C loss	gC13/m^2/s
C13_PROD100C	C13 100-yr wood product C	gC13/m^2
C13_PROD100C_LOSS	C13 loss from 100-yr wood product pool	gC13/m^2/s
C13_PROD10C	C13 10-yr wood product C	gC13/m^2
C13_PROD10C_LOSS	C13 loss from 10-yr wood product pool	gC13/m^2/s
C13_PRODUCT_CLOSS	C13 total carbon loss from wood product pools	gC13/m^2/s
C13_PSNSHA	C13 shaded leaf photosynthesis	umolCO2/m^2/s
C13_PSNSHADE_TO_CPOOL	C13 C fixation from shaded canopy	gC13/m^2/s
C13_PSNSUN	C13 sunlit leaf photosynthesis	umolCO2/m^2/s
C13_PSNSUN_TO_CPOOL	C13 C fixation from sunlit canopy	gC13/m^2/s
C13_RR	C13 root respiration (fine root MR + total root GR)	gC13/m^2/s
C13_SEEDC	C13 pool for seeding new PFTs	gC13/m^2
C13_SOIL1C	C13 soil 1 C	gC13/m^2
C13_SOIL1C_vr	C13 soil 1 C (vertically resolved)	gC13m^3
C13_SOIL2C	C13 soil 2 C	gC13/m^2
C13_SOIL2C_vr	C13 soil 2 C (vertically resolved)	gC13m^3
C13_SOIL3C	C13 soil 3 C	gC13/m^2
C13_SOIL3C_vr	C13 soil 3 C (vertically resolved)	gC13m^3
C13_SOIL4C	C13 soil 4 C	gC13/m^2
C13_SOIL4C_vr	C13 soil 4 C (vertically resolved)	gC13m^3
C13_SOMFIRE	C13 soil organic matter fire losses	gC13/m^2/s
C13_SOMHR	C13 soil organic matter heterotrophic respiration	gC13/m^2/s
C13_SR	C13 total soil respiration (HR + root resp)	gC13/m^2/s
C13_STORAGE_GR	C13 growth resp for growth sent to storage for later display	gC13/m^2/s
C13_STORVEGC	C13 stored vegetation carbon, excluding cpool	gC13/m^2
C13_TOTCOLC	C13 total column carbon, incl veg and cpool	gC13/m^2
C13_TOTECOSYSC	C13 total ecosystem carbon, incl veg but excl cpool	gC13/m^2
C13_TOTFIRE	C13 total ecosystem fire losses	gC13/m^2/s
C13_TOTLITC	C13 total litter carbon	gC13/m^2
C13_TOTLITC_1m	C13 total litter carbon to 1 meter	gC13/m^2
C13_TOTPFTC	C13 total pft-level carbon, including cpool	gC13/m^2
C13_TOTPRODC	C13 total wood product C	gC13/m^2
C13_TOTSOMC	C13 total soil organic matter carbon	gC13/m^2
C13_TOTSOMC_1m	C13 total soil organic matter carbon to 1 meter	gC13/m^2
C13_TOTVEGC	C13 total vegetation carbon, excluding cpool	gC13/m^2
C13_TRANSFER_DEADCROOT_GR	C13 dead coarse root growth respiration from storage	gC13/m^2/s
C13_TRANSFER_DEADSTEM_GR	C13 dead stem growth respiration from storage	gC13/m^2/s
C13_TRANSFER_FROOT_GR	C13 fine root growth respiration from storage	gC13/m^2/s
C13_TRANSFER_GR	C13 growth resp for transfer growth displayed in this timestep	gC13/m^2/s
C13_TRANSFER_LEAF_GR	C13 leaf growth respiration from storage	gC13/m^2/s
C13_TRANSFER_LIVECROOT_GR	C13 live coarse root growth respiration from storage	gC13/m^2/s
C13_TRANSFER_LIVESTEM_GR	C13 live stem growth respiration from storage	gC13/m^2/s
C13_VEGFIRE	C13 pft-level fire loss	gC13/m^2/s
C13_XSMRPOOL	C13 temporary photosynthate C pool	gC13/m^2
C13_atmosphereC	C13 atmosphere C	gC13/m^2
C13_atmosphereC_vr	C13 atmosphere C (vertically resolved)	gC13m^3
C14CWDC_TO_LITR2C	decomp of coarse woody debris C to litter 2 C	gC14/m^2/s
C14CWDC_TO_LITR2C_vr	decomp of coarse woody debris C to litter 2 C	gC14/m^3/s
C14CWDC_TO_LITR3C	decomp of coarse woody debris C to litter 3 C	gC14/m^2/s
C14CWDC_TO_LITR3C_vr	decomp of coarse woody debris C to litter 3 C	gC14/m^3/s
C14LITR1C_TO_SOIL1C	decomp of litter 1 C to soil 1 C	gC14/m^2/s
C14LITR1C_TO_SOIL1C_vr	decomp of litter 1 C to soil 1 C	gC14/m^3/s
C14LITR1_HR_S1	Het. Resp. from litter 1	gC14/m^2/s
C14LITR1_HR_S1_vr	Het. Resp. from litter 1	gC14/m^3/s
C14LITR2C_TO_SOIL1C	decomp of litter 2 C to soil 1 C	gC14/m^2/s
C14LITR2C_TO_SOIL1C_vr	decomp of litter 2 C to soil 1 C	gC14/m^3/s
C14LITR2C_TO_SOIL2C	decomp of litter 2 C to soil 2 C	gC14/m^2/s
C14LITR2C_TO_SOIL2C_vr	decomp of litter 2 C to soil 2 C	gC14/m^3/s
C14LITR2_HR_S1	Het. Resp. from litter 2	gC14/m^2/s
C14LITR2_HR_S1_vr	Het. Resp. from litter 2	gC14/m^3/s
C14LITR2_HR_S2	Het. Resp. from litter 2	gC14/m^2/s
C14LITR2_HR_S2_vr	Het. Resp. from litter 2	gC14/m^3/s
C14LITR3C_TO_SOIL2C	decomp of litter 3 C to soil 2 C	gC14/m^2/s
C14LITR3C_TO_SOIL2C_vr	decomp of litter 3 C to soil 2 C	gC14/m^3/s
C14LITR3C_TO_SOIL3C	decomp of litter 3 C to soil 3 C	gC14/m^2/s
C14LITR3C_TO_SOIL3C_vr	decomp of litter 3 C to soil 3 C	gC14/m^3/s
C14LITR3_HR_S2	Het. Resp. from litter 3	gC14/m^2/s
C14LITR3_HR_S2_vr	Het. Resp. from litter 3	gC14/m^3/s
C14LITR3_HR_S3	Het. Resp. from litter 3	gC14/m^2/s
C14LITR3_HR_S3_vr	Het. Resp. from litter 3	gC14/m^3/s
C14SOIL1C_TO_SOIL2C	decomp of soil 1 C to soil 2 C	gC14/m^2/s
C14SOIL1C_TO_SOIL2C_vr	decomp of soil 1 C to soil 2 C	gC14/m^3/s
C14SOIL1C_TO_SOIL3C	decomp of soil 1 C to soil 3 C	gC14/m^2/s
C14SOIL1C_TO_SOIL3C_vr	decomp of soil 1 C to soil 3 C	gC14/m^3/s
C14SOIL1_HR_S2	Het. Resp. from soil 1	gC14/m^2/s
C14SOIL1_HR_S2_vr	Het. Resp. from soil 1	gC14/m^3/s
C14SOIL1_HR_S3	Het. Resp. from soil 1	gC14/m^2/s
C14SOIL1_HR_S3_vr	Het. Resp. from soil 1	gC14/m^3/s
C14SOIL2C_TO_SOIL1C	decomp of soil 2 C to soil 1 C	gC14/m^2/s
C14SOIL2C_TO_SOIL1C_vr	decomp of soil 2 C to soil 1 C	gC14/m^3/s
C14SOIL2C_TO_SOIL3C	decomp of soil 2 C to soil 3 C	gC14/m^2/s
C14SOIL2C_TO_SOIL3C_vr	decomp of soil 2 C to soil 3 C	gC14/m^3/s
C14SOIL2_HR_S1	Het. Resp. from soil 2	gC14/m^2/s
C14SOIL2_HR_S1_vr	Het. Resp. from soil 2	gC14/m^3/s
C14SOIL2_HR_S3	Het. Resp. from soil 2	gC14/m^2/s
C14SOIL2_HR_S3_vr	Het. Resp. from soil 2	gC14/m^3/s
C14SOIL3C_TO_SOIL1C	decomp of soil 3 C to soil 1 C	gC14/m^2/s
C14SOIL3C_TO_SOIL1C_vr	decomp of soil 3 C to soil 1 C	gC14/m^3/s
C14SOIL3C_TO_SOIL4C	decomp of soil 3 C to soil 4 C	gC14/m^2/s
C14SOIL3C_TO_SOIL4C_vr	decomp of soil 3 C to soil 4 C	gC14/m^3/s
C14SOIL3_HR_S1	Het. Resp. from soil 3	gC14/m^2/s
C14SOIL3_HR_S1_vr	Het. Resp. from soil 3	gC14/m^3/s
C14SOIL3_HR_S4	Het. Resp. from soil 3	gC14/m^2/s
C14SOIL3_HR_S4_vr	Het. Resp. from soil 3	gC14/m^3/s
C14SOIL4_HR_atm	Het. Resp. from soil 4	gC14/m^2/s
C14SOIL4_HR_atm_vr	Het. Resp. from soil 4	gC14/m^3/s
C14_AGNPP	C14 aboveground NPP	gC14/m^2/s
C14_AR	C14 autotrophic respiration (MR + GR)	gC14/m^2/s
C14_BGNPP	C14 belowground NPP	gC14/m^2/s
C14_COL_CTRUNC	C14 column-level sink for C truncation	gC14/m^2
C14_COL_FIRE_CLOSS	C14 total column-level fire C loss	gC14/m^2/s
C14_CPOOL	C14 temporary photosynthate C pool	gC14/m^2
C14_CPOOL_DEADCROOT_GR	C14 dead coarse root growth respiration	gC14/m^2/s
C14_CPOOL_DEADCROOT_STORAGE_GR	C14 dead coarse root growth respiration to storage	gC14/m^2/s
C14_CPOOL_DEADSTEM_GR	C14 dead stem growth respiration	gC14/m^2/s
C14_CPOOL_DEADSTEM_STORAGE_GR	C14 dead stem growth respiration to storage	gC14/m^2/s
C14_CPOOL_FROOT_GR	C14 fine root growth respiration	gC14/m^2/s
C14_CPOOL_FROOT_STORAGE_GR	C14 fine root growth respiration to storage	gC14/m^2/s
C14_CPOOL_LEAF_GR	C14 leaf growth respiration	gC14/m^2/s
C14_CPOOL_LEAF_STORAGE_GR	C14 leaf growth respiration to storage	gC14/m^2/s
C14_CPOOL_LIVECROOT_GR	C14 live coarse root growth respiration	gC14/m^2/s
C14_CPOOL_LIVECROOT_STORAGE_GR	C14 live coarse root growth respiration to storage	gC14/m^2/s
C14_CPOOL_LIVESTEM_GR	C14 live stem growth respiration	gC14/m^2/s
C14_CPOOL_LIVESTEM_STORAGE_GR	C14 live stem growth respiration to storage	gC14/m^2/s
C14_CPOOL_TO_DEADCROOTC	C14 allocation to dead coarse root C	gC14/m^2/s
C14_CPOOL_TO_DEADCROOTC_STORAGE	C14 allocation to dead coarse root C storage	gC14/m^2/s
C14_CPOOL_TO_DEADSTEMC	C14 allocation to dead stem C	gC14/m^2/s
C14_CPOOL_TO_DEADSTEMC_STORAGE	C14 allocation to dead stem C storage	gC14/m^2/s
C14_CPOOL_TO_FROOTC	C14 allocation to fine root C	gC14/m^2/s
C14_CPOOL_TO_FROOTC_STORAGE	C14 allocation to fine root C storage	gC14/m^2/s
C14_CPOOL_TO_GRESP_STORAGE	C14 allocation to growth respiration storage	gC14/m^2/s
C14_CPOOL_TO_LEAFC	C14 allocation to leaf C	gC14/m^2/s
C14_CPOOL_TO_LEAFC_STORAGE	C14 allocation to leaf C storage	gC14/m^2/s
C14_CPOOL_TO_LIVECROOTC	C14 allocation to live coarse root C	gC14/m^2/s
C14_CPOOL_TO_LIVECROOTC_STORAGE	C14 allocation to live coarse root C storage	gC14/m^2/s
C14_CPOOL_TO_LIVESTEMC	C14 allocation to live stem C	gC14/m^2/s
C14_CPOOL_TO_LIVESTEMC_STORAGE	C14 allocation to live stem C storage	gC14/m^2/s
C14_CURRENT_GR	C14 growth resp for new growth displayed in this timestep	gC14/m^2/s
C14_CWDC	C14 coarse woody debris C	gC14/m^2
C14_CWDC_1m	C14 coarse woody debris C to 1 meter	gC14/m^2
C14_CWDC_activelayer	C14 coarse woody debris C in active layer	gC14/m^2
C14_CWDC_vr	C14 coarse woody debris C (vertically resolved)	gC14m^3
C14_DEADCROOTC	C14 dead coarse root C	gC14/m^2
C14_DEADCROOTC_STORAGE	C14 dead coarse root C storage	gC14/m^2
C14_DEADCROOTC_STORAGE_TO_XFER	C14 dead coarse root C shift storage to transfer	gC14/m^2/s
C14_DEADCROOTC_XFER	C14 dead coarse root C transfer	gC14/m^2
C14_DEADCROOTC_XFER_TO_DEADCROOTC	C14 dead coarse root C growth from storage	gC14/m^2/s
C14_DEADSTEMC	C14 dead stem C	gC14/m^2
C14_DEADSTEMC_STORAGE	C14 dead stem C storage	gC14/m^2
C14_DEADSTEMC_STORAGE_TO_XFER	C14 dead stem C shift storage to transfer	gC14/m^2/s
C14_DEADSTEMC_XFER	C14 dead stem C transfer	gC14/m^2
C14_DEADSTEMC_XFER_TO_DEADSTEMC	C14 dead stem C growth from storage	gC14/m^2/s
C14_DISPVEGC	C14 displayed veg carbon, excluding storage and cpool	gC14/m^2
C14_DWT_CLOSS	C14 total carbon loss from land cover conversion	gC14/m^2/s
C14_DWT_CONV_CFLUX	C14 conversion C flux (immediate loss to atm)	gC14/m^2/s
C14_DWT_DEADCROOTC_TO_CWDC	C14 dead coarse root to CWD due to landcover change	gC14/m^2/s
C14_DWT_FROOTC_TO_LITR_CEL_C	C14 fine root to litter due to landcover change	gC14/m^2/s
C14_DWT_FROOTC_TO_LITR_LIG_C	C14 fine root to litter due to landcover change	gC14/m^2/s
C14_DWT_FROOTC_TO_LITR_MET_C	C14 fine root to litter due to landcover change	gC14/m^2/s
C14_DWT_LIVECROOTC_TO_CWDC	C14 live coarse root to CWD due to landcover change	gC14/m^2/s
C14_DWT_PROD100C_GAIN	C14 addition to 100-yr wood product pool	gC14/m^2/s
C14_DWT_PROD10C_GAIN	C14 addition to 10-yr wood product pool	gC14/m^2/s
C14_DWT_SEEDC_TO_DEADSTEM	C14 seed source to PFT-level deadstem	gC14/m^2/s
C14_DWT_SEEDC_TO_LEAF	C14 seed source to PFT-level leaf	gC14/m^2/s
C14_ER	C14 total ecosystem respiration, autotrophic + heterotrophic	gC14/m^2/s
C14_FROOTC	C14 fine root C	gC14/m^2
C14_FROOTC_STORAGE	C14 fine root C storage	gC14/m^2
C14_FROOTC_STORAGE_TO_XFER	C14 fine root C shift storage to transfer	gC14/m^2/s
C14_FROOTC_TO_LITTER	C14 fine root C litterfall	gC14/m^2/s
C14_FROOTC_XFER	C14 fine root C transfer	gC14/m^2
C14_FROOTC_XFER_TO_FROOTC	C14 fine root C growth from storage	gC14/m^2/s
C14_FROOT_MR	C14 fine root maintenance respiration	gC14/m^2/s
C14_GPP	C14 gross primary production	gC14/m^2/s
C14_GR	C14 total growth respiration	gC14/m^2/s
C14_GRESP_STORAGE	C14 growth respiration storage	gC14/m^2
C14_GRESP_STORAGE_TO_XFER	C14 growth respiration shift storage to transfer	gC14/m^2/s
C14_GRESP_XFER	C14 growth respiration transfer	gC14/m^2
C14_HR	C14 total heterotrophic respiration	gC14/m^2/s
C14_LEAFC	C14 leaf C	gC14/m^2
C14_LEAFC_STORAGE	C14 leaf C storage	gC14/m^2
C14_LEAFC_STORAGE_TO_XFER	C14 leaf C shift storage to transfer	gC14/m^2/s
C14_LEAFC_TO_LITTER	C14 leaf C litterfall	gC14/m^2/s
C14_LEAFC_XFER	C14 leaf C transfer	gC14/m^2
C14_LEAFC_XFER_TO_LEAFC	C14 leaf C growth from storage	gC14/m^2/s
C14_LEAF_MR	C14 leaf maintenance respiration	gC14/m^2/s
C14_LITFALL	C14 litterfall (leaves and fine roots)	gC14/m^2/s
C14_LITFIRE	C14 litter fire losses	gC14/m^2/s
C14_LITHR	C14 fine root C litterfall to litter 3 C	gC14/m^2/s
C14_LITR1C	C14 litter 1 C	gC14/m^2
C14_LITR1C_1m	C14 litter 1 C to 1 meter	gC14/m^2
C14_LITR1C_activelayer	C14 litter 1 C in active layer	gC14/m^2
C14_LITR1C_vr	C14 litter 1 C (vertically resolved)	gC14m^3
C14_LITR2C	C14 litter 2 C	gC14/m^2
C14_LITR2C_1m	C14 litter 2 C to 1 meter	gC14/m^2
C14_LITR2C_activelayer	C14 litter 2 C in active layer	gC14/m^2
C14_LITR2C_vr	C14 litter 2 C (vertically resolved)	gC14m^3
C14_LITR3C	C14 litter 3 C	gC14/m^2
C14_LITR3C_1m	C14 litter 3 C to 1 meter	gC14/m^2
C14_LITR3C_activelayer	C14 litter 3 C in active layer	gC14/m^2
C14_LITR3C_vr	C14 litter 3 C (vertically resolved)	gC14m^3
C14_LIVECROOTC	C14 live coarse root C	gC14/m^2
C14_LIVECROOTC_STORAGE	C14 live coarse root C storage	gC14/m^2
C14_LIVECROOTC_STORAGE_TO_XFER	C14 live coarse root C shift storage to transfer	gC14/m^2/s
C14_LIVECROOTC_TO_DEADCROOTC	C14 live coarse root C turnover	gC14/m^2/s
C14_LIVECROOTC_XFER	C14 live coarse root C transfer	gC14/m^2
C14_LIVECROOTC_XFER_TO_LIVECROOTC	C14 live coarse root C growth from storage	gC14/m^2/s
C14_LIVECROOT_MR	C14 live coarse root maintenance respiration	gC14/m^2/s
C14_LIVESTEMC	C14 live stem C	gC14/m^2
C14_LIVESTEMC_STORAGE	C14 live stem C storage	gC14/m^2
C14_LIVESTEMC_STORAGE_TO_XFER	C14 live stem C shift storage to transfer	gC14/m^2/s
C14_LIVESTEMC_TO_DEADSTEMC	C14 live stem C turnover	gC14/m^2/s
C14_LIVESTEMC_XFER	C14 live stem C transfer	gC14/m^2
C14_LIVESTEMC_XFER_TO_LIVESTEMC	C14 live stem C growth from storage	gC14/m^2/s
C14_LIVESTEM_MR	C14 live stem maintenance respiration	gC14/m^2/s
C14_MR	C14 maintenance respiration	gC14/m^2/s
C14_M_CWDC_TO_FIRE	C14	gC14/m^2
C14_M_CWDC_TO_FIRE_vr	C14	gC14/m^3
C14_M_DEADCROOTC_STORAGE_TO_FIRE	C14 dead coarse root C storage fire loss	gC14/m^2/s
C14_M_DEADCROOTC_STORAGE_TO_LITTER	C14 dead coarse root C storage mortality	gC14/m^2/s
C14_M_DEADCROOTC_TO_FIRE	C14 dead coarse root C fire loss	gC14/m^2/s
C14_M_DEADCROOTC_TO_LITTER	C14 dead coarse root C mortality	gC14/m^2/s
C14_M_DEADCROOTC_TO_LITTER_FIRE	C14 dead coarse root C fire mortality to litter	gC14/m^2/s
C14_M_DEADCROOTC_XFER_TO_FIRE	C14 dead coarse root C transfer fire loss	gC14/m^2/s
C14_M_DEADCROOTC_XFER_TO_LITTER	C14 dead coarse root C transfer mortality	gC14/m^2/s
C14_M_DEADSTEMC_STORAGE_TO_FIRE	C14 dead stem C storage fire loss	gC14/m^2/s
C14_M_DEADSTEMC_STORAGE_TO_LITTER	C14 dead stem C storage mortality	gC14/m^2/s
C14_M_DEADSTEMC_TO_FIRE	C14 dead stem C fire loss	gC14/m^2/s
C14_M_DEADSTEMC_TO_LITTER	C14 dead stem C mortality	gC14/m^2/s
C14_M_DEADSTEMC_TO_LITTER_FIRE	C14 dead stem C fire mortality to litter	gC14/m^2/s
C14_M_DEADSTEMC_XFER_TO_FIRE	C14 dead stem C transfer fire loss	gC14/m^2/s
C14_M_DEADSTEMC_XFER_TO_LITTER	C14 dead stem C transfer mortality	gC14/m^2/s
C14_M_FROOTC_STORAGE_TO_FIRE	C14 fine root C storage fire loss	gC14/m^2/s
C14_M_FROOTC_STORAGE_TO_LITTER	C14 fine root C storage mortality	gC14/m^2/s
C14_M_FROOTC_TO_FIRE	C14 fine root C fire loss	gC14/m^2/s
C14_M_FROOTC_TO_LITTER	C14 fine root C mortality	gC14/m^2/s
C14_M_FROOTC_XFER_TO_FIRE	C14 fine root C transfer fire loss	gC14/m^2/s
C14_M_FROOTC_XFER_TO_LITTER	C14 fine root C transfer mortality	gC14/m^2/s
C14_M_GRESP_STORAGE_TO_FIRE	C14 growth respiration storage fire loss	gC14/m^2/s
C14_M_GRESP_STORAGE_TO_LITTER	C14 growth respiration storage mortality	gC14/m^2/s
C14_M_GRESP_XFER_TO_FIRE	C14 growth respiration transfer fire loss	gC14/m^2/s
C14_M_GRESP_XFER_TO_LITTER	C14 growth respiration transfer mortality	gC14/m^2/s
C14_M_LEAFC_STORAGE_TO_FIRE	C14 leaf C storage fire loss	gC14/m^2/s
C14_M_LEAFC_STORAGE_TO_LITTER	C14 leaf C storage mortality	gC14/m^2/s
C14_M_LEAFC_TO_FIRE	C14 leaf C fire loss	gC14/m^2/s
C14_M_LEAFC_TO_LITTER	C14 leaf C mortality	gC14/m^2/s
C14_M_LEAFC_XFER_TO_FIRE	C14 leaf C transfer fire loss	gC14/m^2/s
C14_M_LEAFC_XFER_TO_LITTER	C14 leaf C transfer mortality	gC14/m^2/s
C14_M_LITR1C_TO_FIRE	C14	gC14/m^2
C14_M_LITR1C_TO_FIRE_vr	C14	gC14/m^3
C14_M_LITR2C_TO_FIRE	C14	gC14/m^2
C14_M_LITR2C_TO_FIRE_vr	C14	gC14/m^3
C14_M_LITR3C_TO_FIRE	C14	gC14/m^2
C14_M_LITR3C_TO_FIRE_vr	C14	gC14/m^3
C14_M_LIVECROOTC_STORAGE_TO_FIRE	C14 live coarse root C storage fire loss	gC14/m^2/s
C14_M_LIVECROOTC_STORAGE_TO_LITTER	C14 live coarse root C storage mortality	gC14/m^2/s
C14_M_LIVECROOTC_TO_FIRE	C14 live coarse root C fire loss	gC14/m^2/s
C14_M_LIVECROOTC_TO_LITTER	C14 live coarse root C mortality	gC14/m^2/s
C14_M_LIVECROOTC_XFER_TO_FIRE	C14 live coarse root C transfer fire loss	gC14/m^2/s
C14_M_LIVECROOTC_XFER_TO_LITTER	C14 live coarse root C transfer mortality	gC14/m^2/s
C14_M_LIVESTEMC_STORAGE_TO_FIRE	C14 live stem C storage fire loss	gC14/m^2/s
C14_M_LIVESTEMC_STORAGE_TO_LITTER	C14 live stem C storage mortality	gC14/m^2/s
C14_M_LIVESTEMC_TO_FIRE	C14 live stem C fire loss	gC14/m^2/s
C14_M_LIVESTEMC_TO_LITTER	C14 live stem C mortality	gC14/m^2/s
C14_M_LIVESTEMC_XFER_TO_FIRE	C14 live stem C transfer fire loss	gC14/m^2/s
C14_M_LIVESTEMC_XFER_TO_LITTER	C14 live stem C transfer mortality	gC14/m^2/s
C14_NEE	C14 net ecosystem exchange of carbon, includes fire flux, positive for source	gC14/m^2/s
C14_NEP	C14 net ecosystem production, excludes fire flux, positive for sink	gC14/m^2/s
C14_NPP	C14 net primary production	gC14/m^2/s
C14_PFT_CTRUNC	C14 pft-level sink for C truncation	gC14/m^2
C14_PFT_FIRE_CLOSS	C14 total pft-level fire C loss	gC14/m^2/s
C14_PROD100C	C14 100-yr wood product C	gC14/m^2
C14_PROD100C_LOSS	C14 loss from 100-yr wood product pool	gC14/m^2/s
C14_PROD10C	C14 10-yr wood product C	gC14/m^2
C14_PROD10C_LOSS	C14 loss from 10-yr wood product pool	gC14/m^2/s
C14_PRODUCT_CLOSS	C14 total carbon loss from wood product pools	gC14/m^2/s
C14_PSNSHA	C14 shaded leaf photosynthesis	umolCO2/m^2/s
C14_PSNSHADE_TO_CPOOL	C14 C fixation from shaded canopy	gC14/m^2/s
C14_PSNSUN	C14 sunlit leaf photosynthesis	umolCO2/m^2/s
C14_PSNSUN_TO_CPOOL	C14 C fixation from sunlit canopy	gC14/m^2/s
C14_RR	C14 root respiration (fine root MR + total root GR)	gC14/m^2/s
C14_SEEDC	C14 pool for seeding new PFTs	gC14/m^2
C14_SOIL1C	C14 soil 1 C	gC14/m^2
C14_SOIL1C_1m	C14 soil 1 C to 1 meter	gC14/m^2
C14_SOIL1C_activelayer	C14 soil 1 C in active layer	gC14/m^2
C14_SOIL1C_vr	C14 soil 1 C (vertically resolved)	gC14m^3
C14_SOIL2C	C14 soil 2 C	gC14/m^2
C14_SOIL2C_1m	C14 soil 2 C to 1 meter	gC14/m^2
C14_SOIL2C_activelayer	C14 soil 2 C in active layer	gC14/m^2
C14_SOIL2C_vr	C14 soil 2 C (vertically resolved)	gC14m^3
C14_SOIL3C	C14 soil 3 C	gC14/m^2
C14_SOIL3C_1m	C14 soil 3 C to 1 meter	gC14/m^2
C14_SOIL3C_activelayer	C14 soil 3 C in active layer	gC14/m^2
C14_SOIL3C_vr	C14 soil 3 C (vertically resolved)	gC14m^3
C14_SOIL4C	C14 soil 4 C	gC14/m^2
C14_SOIL4C_1m	C14 soil 4 C to 1 meter	gC14/m^2
C14_SOIL4C_activelayer	C14 soil 4 C in active layer	gC14/m^2
C14_SOIL4C_vr	C14 soil 4 C (vertically resolved)	gC14m^3
C14_SOMFIRE	C14 soil organic matter fire losses	gC14/m^2/s
C14_SOMHR	C14 soil organic matter heterotrophic respiration	gC14/m^2/s
C14_SR	C14 total soil respiration (HR + root resp)	gC14/m^2/s
C14_STORAGE_GR	C14 growth resp for growth sent to storage for later display	gC14/m^2/s
C14_STORVEGC	C14 stored vegetation carbon, excluding cpool	gC14/m^2
C14_TOTCOLC	C14 total column carbon, incl veg and cpool	gC14/m^2
C14_TOTECOSYSC	C14 total ecosystem carbon, incl veg but excl cpool	gC14/m^2
C14_TOTFIRE	C14 total ecosystem fire losses	gC14/m^2/s
C14_TOTLITC	C14 total litter carbon	gC14/m^2
C14_TOTLITC_1m	C14 total litter carbon to 1 meter	gC14/m^2
C14_TOTPFTC	C14 total pft-level carbon, including cpool	gC14/m^2
C14_TOTPRODC	C14 total wood product C	gC14/m^2
C14_TOTSOMC	C14 total soil organic matter carbon	gC14/m^2
C14_TOTSOMC_1m	C14 total soil organic matter carbon to 1 meter	gC14/m^2
C14_TOTVEGC	C14 total vegetation carbon, excluding cpool	gC14/m^2
C14_TRANSFER_DEADCROOT_GR	C14 dead coarse root growth respiration from storage	gC14/m^2/s
C14_TRANSFER_DEADSTEM_GR	C14 dead stem growth respiration from storage	gC14/m^2/s
C14_TRANSFER_FROOT_GR	C14 fine root growth respiration from storage	gC14/m^2/s
C14_TRANSFER_GR	C14 growth resp for transfer growth displayed in this timestep	gC14/m^2/s
C14_TRANSFER_LEAF_GR	C14 leaf growth respiration from storage	gC14/m^2/s
C14_TRANSFER_LIVECROOT_GR	C14 live coarse root growth respiration from storage	gC14/m^2/s
C14_TRANSFER_LIVESTEM_GR	C14 live stem growth respiration from storage	gC14/m^2/s
C14_VEGFIRE	C14 pft-level fire loss	gC14/m^2/s
C14_XSMRPOOL	C14 temporary photosynthate C pool	gC14/m^2
C14_atmosphereC	C14 atmosphere C	gC14/m^2
C14_atmosphereC_1m	C14 atmosphere C to 1 meter	gC14/m^2
C14_atmosphereC_activelayer	C14 atmosphere C in active layer	gC14/m^2
C14_atmosphereC_vr	C14 atmosphere C (vertically resolved)	gC14m^3
CANNAVG_T2M	annual average of 2m air temperature	K
CANNSUM_NPP	annual sum of column-level NPP	gC/m^2/s
CGRND	deriv. of soil energy flux wrt to soil temp	W/m^2/K
CGRNDL	deriv. of soil latent heat flux wrt soil temp	W/m^2/K
CGRNDS	deriv. of soil sensible heat flux wrt soil temp	W/m^2/K
CH4PROD	Gridcell total production of CH4	gC/m2/s
CH4STRESS_SAT	Ratio of methane available to total potential sink for non-inundated area	unitless
CH4STRESS_UNSAT	Ratio of methane available to total potential sink for inundated / lake area	unitless
CH4_AERE_DEPTH_SAT	CH4 soil aerenchyma loss for inundated / lake area (including transpiration flux if activated)	mol/m3/s
CH4_AERE_DEPTH_UNSAT	CH4 soil aerenchyma loss for non-inundated area (including transpiration flux if activated)	mol/m3/s
CH4_EBUL_DEPTH_SAT	CH4 soil ebullition for inundated / lake area	mol/m3/s
CH4_EBUL_DEPTH_UNSAT	CH4 soil ebullition for non-inundated area	mol/m3/s
CH4_EBUL_TOTAL_SAT	ebullition surface CH4 flux; (+ to atm)	mol/m2/s
CH4_EBUL_TOTAL_UNSAT	ebullition surface CH4 flux; (+ to atm)	mol/m2/s
CH4_OXID_DEPTH_LAKE	CH4 oxidation in each soil layer, lake col. only	mol/m2/s
CH4_OXID_DEPTH_SAT	CH4 soil oxidation for inundated / lake area	mol/m3/s
CH4_OXID_DEPTH_UNSAT	CH4 soil oxidation for non-inundated area	mol/m3/s
CH4_PROD_DEPTH_LAKE	CH4 production in each soil layer, lake col. only	mol/m3/s
CH4_PROD_DEPTH_SAT	CH4 soil production for inundated / lake area	mol/m3/s
CH4_PROD_DEPTH_UNSAT	CH4 soil production for non-inundated area	mol/m3/s
CH4_SURF_AERE_SAT	aerenchyma surface CH4 flux for inundated area; (+ to atm)	mol/m2/s
CH4_SURF_AERE_UNSAT	aerenchyma surface CH4 flux for non-inundated area; (+ to atm)	mol/m2/s
CH4_SURF_DIFF_LAKE	diffusive surface CH4 flux, lake col. only (+ to atm)	mol/m2/s
CH4_SURF_DIFF_SAT	diffusive surface CH4 flux for inundated / lake area; (+ to atm)	mol/m2/s
CH4_SURF_DIFF_UNSAT	diffusive surface CH4 flux for non-inundated area; (+ to atm)	mol/m2/s
CH4_SURF_EBUL_LAKE	ebullition surface CH4 flux, lake col. only (+ to atm)	mol/m2/s
CH4_SURF_EBUL_SAT	ebullition surface CH4 flux for inundated / lake area; (+ to atm)	mol/m2/s
CH4_SURF_EBUL_UNSAT	ebullition surface CH4 flux for non-inundated area; (+ to atm)	mol/m2/s
CH4_TRAN_DEPTH_SAT	CH4 soil loss from transpiration for inundated / lake area	mol/m3/s
CH4_TRAN_DEPTH_UNSAT	CH4 soil loss from transpiration for non-inundated area	mol/m3/s
COL_CTRUNC	column-level sink for C truncation	gC/m^2
COL_FIRE_CLOSS	total column-level fire C loss for non-peat fires outside land-type converted region	gC/m^2/s
COL_FIRE_NLOSS	total column-level fire N loss	gN/m^2/s
COL_NTRUNC	column-level sink for N truncation	gN/m^2
CONC_CH4_LAKE	CH4 Concentration each soil layer, lake col. only	mol/m3
CONC_CH4_SAT	CH4 soil Concentration for inundated / lake area	mol/m3
CONC_CH4_UNSAT	CH4 soil Concentration for non-inundated area	mol/m3
CONC_O2_LAKE	O2 Concentration each soil layer, lake col. only	mol/m3
CONC_O2_SAT	O2 soil Concentration for inundated / lake area	mol/m3
CONC_O2_UNSAT	O2 soil Concentration for non-inundated area	mol/m3
COSZEN	cosine of solar zenith angle	none
CP	cp coefficient for VOC calc	non
CPOOL	temporary photosynthate C pool	gC/m^2
CPOOL_DEADCROOT_GR	dead coarse root growth respiration	gC/m^2/s
CPOOL_DEADCROOT_STORAGE_GR	dead coarse root growth respiration to storage	gC/m^2/s
CPOOL_DEADSTEM_GR	dead stem growth respiration	gC/m^2/s
CPOOL_DEADSTEM_STORAGE_GR	dead stem growth respiration to storage	gC/m^2/s
CPOOL_FROOT_GR	fine root growth respiration	gC/m^2/s
CPOOL_FROOT_STORAGE_GR	fine root growth respiration to storage	gC/m^2/s
CPOOL_LEAF_GR	leaf growth respiration	gC/m^2/s
CPOOL_LEAF_STORAGE_GR	leaf growth respiration to storage	gC/m^2/s
CPOOL_LIVECROOT_GR	live coarse root growth respiration	gC/m^2/s
CPOOL_LIVECROOT_STORAGE_GR	live coarse root growth respiration to storage	gC/m^2/s
CPOOL_LIVESTEM_GR	live stem growth respiration	gC/m^2/s
CPOOL_LIVESTEM_STORAGE_GR	live stem growth respiration to storage	gC/m^2/s
CPOOL_TO_DEADCROOTC	allocation to dead coarse root C	gC/m^2/s
CPOOL_TO_DEADCROOTC_STORAGE	allocation to dead coarse root C storage	gC/m^2/s
CPOOL_TO_DEADSTEMC	allocation to dead stem C	gC/m^2/s
CPOOL_TO_DEADSTEMC_STORAGE	allocation to dead stem C storage	gC/m^2/s
CPOOL_TO_FROOTC	allocation to fine root C	gC/m^2/s
CPOOL_TO_FROOTC_STORAGE	allocation to fine root C storage	gC/m^2/s
CPOOL_TO_GRESP_STORAGE	allocation to growth respiration storage	gC/m^2/s
CPOOL_TO_LEAFC	allocation to leaf C	gC/m^2/s
CPOOL_TO_LEAFC_STORAGE	allocation to leaf C storage	gC/m^2/s
CPOOL_TO_LIVECROOTC	allocation to live coarse root C	gC/m^2/s
CPOOL_TO_LIVECROOTC_STORAGE	allocation to live coarse root C storage	gC/m^2/s
CPOOL_TO_LIVESTEMC	allocation to live stem C	gC/m^2/s
CPOOL_TO_LIVESTEMC_STORAGE	allocation to live stem C storage	gC/m^2/s
CROOT_PROF	profile for litter C and N inputs from coarse roots	1/m
CURRENT_GR	growth resp for new growth displayed in this timestep	gC/m^2/s
CWDC	CWD C	gC/m^2
CWDC_1m	CWD C to 1 meter	gC/m^2
CWDC_30cm	CWD C to 30 cm	gC/m^2
CWDC_HR	coarse woody debris C heterotrophic respiration	gC/m^2/s
CWDC_LOSS	coarse woody debris C loss	gC/m^2/s
CWDC_TO_LITR2C	decomp of coarse woody debris C to litter 2 C	gC/m^2/s
CWDC_TO_LITR2C_vr	decomp of coarse woody debris C to litter 2 C	gC/m^3/s
CWDC_TO_LITR3C	decomp of coarse woody debris C to litter 3 C	gC/m^2/s
CWDC_TO_LITR3C_vr	decomp of coarse woody debris C to litter 3 C	gC/m^3/s
CWDC_activelayer	CWD C in active layer	gC/m^2
CWDC_vr	CWD C (vertically resolved)	gC/m^3
CWDN	CWD C	gN/m^2
CWDN_1m	CWD N to 1 meter	gN/m^2
CWDN_30cm	CWD N to 30 cm	gN/m^2
CWDN_activelayer	CWD N in active layer	gN/m^2
CWDN_vr	CWD N (vertically resolved)	gN/m^3
C_ALLOMETRY	C allocation index	none
DAYL	daylength	s
DAYS_ACTIVE	number of days since last dormancy	days
DEADCROOTC	dead coarse root C	gC/m^2
DEADCROOTC_STORAGE	dead coarse root C storage	gC/m^2
DEADCROOTC_STORAGE_TO_XFER	dead coarse root C shift storage to transfer	gC/m^2/s
DEADCROOTC_XFER	dead coarse root C transfer	gC/m^2
DEADCROOTC_XFER_TO_DEADCROOTC	dead coarse root C growth from storage	gC/m^2/s
DEADCROOTN	dead coarse root N	gN/m^2
DEADCROOTN_STORAGE	dead coarse root N storage	gN/m^2
DEADCROOTN_STORAGE_TO_XFER	dead coarse root N shift storage to transfer	gN/m^2/s
DEADCROOTN_XFER	dead coarse root N transfer	gN/m^2
DEADCROOTN_XFER_TO_DEADCROOTN	dead coarse root N growth from storage	gN/m^2/s
DEADSTEMC	dead stem C	gC/m^2
DEADSTEMC_STORAGE	dead stem C storage	gC/m^2
DEADSTEMC_STORAGE_TO_XFER	dead stem C shift storage to transfer	gC/m^2/s
DEADSTEMC_XFER	dead stem C transfer	gC/m^2
DEADSTEMC_XFER_TO_DEADSTEMC	dead stem C growth from storage	gC/m^2/s
DEADSTEMN	dead stem N	gN/m^2
DEADSTEMN_STORAGE	dead stem N storage	gN/m^2
DEADSTEMN_STORAGE_TO_XFER	dead stem N shift storage to transfer	gN/m^2/s
DEADSTEMN_XFER	dead stem N transfer	gN/m^2
DEADSTEMN_XFER_TO_DEADSTEMN	dead stem N growth from storage	gN/m^2/s
DECL	solar declination angle	radians
DENIT	total rate of denitrification	gN/m^2/s
DEWMX	Maximum allowed dew	mm
DGNETDT	derivative of net ground heat flux wrt soil temp	W/m^2/K
DISPLA	displacement height	m
DISPVEGC	displayed veg carbon, excluding storage and cpool	gC/m^2
DISPVEGN	displayed vegetation nitrogen	gN/m^2
DLRAD	downward longwave radiation below the canopy	W/m^2
DORMANT_FLAG	dormancy flag	none
DOWNREG	fractional reduction in GPP due to N limitation	proportion
DPVLTRB1	turbulent deposition velocity 1	m/s
DPVLTRB2	turbulent deposition velocity 2	m/s
DPVLTRB3	turbulent deposition velocity 3	m/s
DPVLTRB4	turbulent deposition velocity 4	m/s
DSTDEP	total dust deposition (dry+wet) from atmosphere	kg/m^2/s
DSTFLXT	total surface dust emission	kg/m2/s
DT_VEG	change in t_veg, last iteration	K
DWT_CLOSS	total carbon loss from land cover conversion	gC/m^2/s
DWT_CONV_CFLUX	conversion C flux (immediate loss to atm)	gC/m^2/s
DWT_CONV_NFLUX	conversion N flux (immediate loss to atm)	gN/m^2/s
DWT_DEADCROOTC_TO_CWDC	dead coarse root to CWD due to landcover change	gC/m^2/s
DWT_DEADCROOTN_TO_CWDN	dead coarse root to CWD due to landcover change	gN/m^2/s
DWT_FROOTC_TO_LITR_CEL_C	fine root to litter due to landcover change	gC/m^2/s
DWT_FROOTC_TO_LITR_LIG_C	fine root to litter due to landcover change	gC/m^2/s
DWT_FROOTC_TO_LITR_MET_C	fine root to litter due to landcover change	gC/m^2/s
DWT_FROOTN_TO_LITR_CEL_N	fine root to litter due to landcover change	gN/m^2/s
DWT_FROOTN_TO_LITR_LIG_N	fine root to litter due to landcover change	gN/m^2/s
DWT_FROOTN_TO_LITR_MET_N	fine root to litter due to landcover change	gN/m^2/s
DWT_LIVECROOTC_TO_CWDC	live coarse root to CWD due to landcover change	gC/m^2/s
DWT_LIVECROOTN_TO_CWDN	live coarse root to CWD due to landcover change	gN/m^2/s
DWT_NLOSS	total nitrogen loss from landcover conversion	gN/m^2/s
DWT_PROD100C_GAIN	landcover change-driven addition to 100-yr wood product pool	gC/m^2/s
DWT_PROD100N_GAIN	addition to 100-yr wood product pool	gN/m^2/s
DWT_PROD10C_GAIN	landcover change-driven addition to 10-yr wood product pool	gC/m^2/s
DWT_PROD10N_GAIN	addition to 10-yr wood product pool	gN/m^2/s
DWT_SEEDC_TO_DEADSTEM	seed source to PFT-level deadstem	gC/m^2/s
DWT_SEEDC_TO_LEAF	seed source to PFT-level leaf	gC/m^2/s
DWT_SEEDN_TO_DEADSTEM	seed source to PFT-level deadstem	gN/m^2/s
DWT_SEEDN_TO_LEAF	seed source to PFT-level leaf	gN/m^2/s
EFF_POROSITY	effective porosity = porosity - vol_ice	proportion
EFLX_DYNBAL	dynamic land cover change conversion energy flux	W/m^2
EFLX_GNET	net heat flux into ground	W/m^2
EFLX_GRND_LAKE	net heat flux into lake/snow surface, excluding light transmission	W/m^2
EFLX_LH_TOT	total latent heat flux [+ to atm]	W/m^2
EFLX_LH_TOT_R	Rural total evaporation	W/m^2
EFLX_LH_TOT_U	Urban total evaporation	W/m^2
EFLX_SOIL_GRND	soil heat flux [+ into soil]	W/m^2
ELAI	exposed one-sided leaf area index	m^2/m^2
EMG	ground emissivity	proportion
EMV	vegetation emissivity	proportion
EOPT	Eopt coefficient for VOC calc	non
ER	total ecosystem respiration, autotrophic + heterotrophic	gC/m^2/s
ERRH2O	total water conservation error	mm
ERRH2OSNO	imbalance in snow depth (liquid water)	mm
ERRSEB	surface energy conservation error	W/m^2
ERRSOI	soil/lake energy conservation error	W/m^2
ERRSOL	solar radiation conservation error	W/m^2
ESAI	exposed one-sided stem area index	m^2/m^2
EXCESS_CFLUX	C flux not allocated due to downregulation	gC/m^2/s
FAREA_BURNED	timestep fractional area burned	proportion
FCEV	canopy evaporation	W/m^2
FCH4	Gridcell surface CH4 flux to atmosphere (+ to atm)	kgC/m2/s
FCH4TOCO2	Gridcell oxidation of CH4 to CO2	gC/m2/s
FCH4_DFSAT	CH4 additional flux due to changing fsat, vegetated landunits only	kgC/m2/s
FCOV	fractional impermeable area	unitless
FCTR	canopy transpiration	W/m^2
FDRY	fraction of foliage that is green and dry	proportion
FERT	fertilizer added	gN/m^2/s
FERT_COUNTER	time left to fertilize	seconds
FERT_TO_SMINN	fertilizer to soil mineral N	gN/m^2/s
FGEV	ground evaporation	W/m^2
FGR	heat flux into soil/snow including snow melt	W/m^2
FGR12	heat flux between soil layers 1 and 2	W/m^2
FGR_R	Rural heat flux into soil/snow including snow melt	W/m^2
FGR_SOIL_R	Rural downward heat flux at interface below each soil layer	watt/m^2
FGR_U	Urban heat flux into soil/snow including snow melt	W/m^2
FH2OSFC	fraction of ground covered by surface water	unitless
FINUNDATED	fractional inundated area of vegetated columns	unitless
FINUNDATED_LAG	time-lagged inundated fraction of vegetated columns	unitless
FIRA	net infrared (longwave) radiation	W/m^2
FIRA_R	Rural net infrared (longwave) radiation	W/m^2
FIRA_U	Urban net infrared (longwave) radiation	W/m^2
FIRE	emitted infrared (longwave) radiation	W/m^2
FLDS	atmospheric longwave radiation	W/m^2
FMAX_DENIT_CARBONSUBSTRATE	FMAX_DENIT_CARBONSUBSTRATE	gN/m^3/s
FMAX_DENIT_NITRATE	FMAX_DENIT_NITRATE	gN/m^3/s
FPG	fraction of potential gpp	proportion
FPHR	fraction of potential HR due to N limitation	unitless
FPI	fraction of potential immobilization	proportion
FPSN	photosynthesis	umol/m2s
FPSN_WC	Rubisco-limited photosynthesis	umol/m2s
FPSN_WJ	RuBP-limited photosynthesis	umol/m2s
FPSN_WP	Product-limited photosynthesis	umol/m2s
FRAC_ICEOLD	fraction of ice relative to the tot water	proportion
FROOTC	fine root C	gC/m^2
FROOTC_ALLOC	fine root C allocation	gC/m^2/s
FROOTC_LOSS	fine root C loss	gC/m^2/s
FROOTC_STORAGE	fine root C storage	gC/m^2
FROOTC_STORAGE_TO_XFER	fine root C shift storage to transfer	gC/m^2/s
FROOTC_TO_LITTER	fine root C litterfall	gC/m^2/s
FROOTC_XFER	fine root C transfer	gC/m^2
FROOTC_XFER_TO_FROOTC	fine root C growth from storage	gC/m^2/s
FROOTN	fine root N	gN/m^2
FROOTN_STORAGE	fine root N storage	gN/m^2
FROOTN_STORAGE_TO_XFER	fine root N shift storage to transfer	gN/m^2/s
FROOTN_TO_LITTER	fine root N litterfall	gN/m^2/s
FROOTN_XFER	fine root N transfer	gN/m^2
FROOTN_XFER_TO_FROOTN	fine root N growth from storage	gN/m^2/s
FROOT_MR	fine root maintenance respiration	gC/m^2/s
FROOT_PROF	profile for litter C and N inputs from fine roots	1/m
FROST_TABLE	frost table depth (vegetated landunits only)	m
FSA	absorbed solar radiation	W/m^2
FSAT	fractional area with water table at surface	unitless
FSA_R	Rural absorbed solar radiation	W/m^2
FSA_U	Urban absorbed solar radiation	W/m^2
FSD24	direct radiation (last 24hrs)	K
FSD240	direct radiation (last 240hrs)	K
FSDS	atmospheric incident solar radiation	W/m^2
FSDSND	direct nir incident solar radiation	W/m^2
FSDSNDLN	direct nir incident solar radiation at local noon	W/m^2
FSDSNI	diffuse nir incident solar radiation	W/m^2
FSDSVD	direct vis incident solar radiation	W/m^2
FSDSVDLN	direct vis incident solar radiation at local noon	W/m^2
FSDSVI	diffuse vis incident solar radiation	W/m^2
FSDSVILN	diffuse vis incident solar radiation at local noon	W/m^2
FSH	sensible heat	W/m^2
FSH_G	sensible heat from ground	W/m^2
FSH_NODYNLNDUSE	sensible heat not including correction for land use change	W/m^2
FSH_R	Rural sensible heat	W/m^2
FSH_U	Urban sensible heat	W/m^2
FSH_V	sensible heat from veg	W/m^2
FSI24	indirect radiation (last 24hrs)	K
FSI240	indirect radiation (last 240hrs)	K
FSM	snow melt heat flux	W/m^2
FSM_R	Rural snow melt heat flux	W/m^2
FSM_U	Urban snow melt heat flux	W/m^2
FSNO	fraction of ground covered by snow	unitless
FSNO_EFF	effective fraction of ground covered by snow	unitless
FSR	reflected solar radiation	W/m^2
FSRND	direct nir reflected solar radiation	W/m^2
FSRNDLN	direct nir reflected solar radiation at local noon	W/m^2
FSRNI	diffuse nir reflected solar radiation	W/m^2
FSRVD	direct vis reflected solar radiation	W/m^2
FSRVDLN	direct vis reflected solar radiation at local noon	W/m^2
FSRVI	diffuse vis reflected solar radiation	W/m^2
FSUN	sunlit fraction of canopy	proportion
FSUN24	fraction sunlit (last 24hrs)	K
FSUN240	fraction sunlit (last 240hrs)	K
FUELC	fuel load	gC/m^2
FV	friction velocity for dust model	m/s
FWET	fraction of canopy that is wet	proportion
F_DENIT	denitrification flux	gN/m^3/s
F_DENIT_BASE	F_DENIT_BASE	gN/m^3/s
F_N2O_DENIT	denitrification N2O flux	gN/m^2/s
F_N2O_NIT	nitrification N2O flux	gN/m^2/s
F_NIT	nitrification flux	gN/m^3/s
GAMMA	total gamma for VOC calc	non
GAMMAA	gamma A for VOC calc	non
GAMMAC	gamma C for VOC calc	non
GAMMAL	gamma L for VOC calc	non
GAMMAP	gamma P for VOC calc	non
GAMMAS	gamma S for VOC calc	non
GAMMAT	gamma T for VOC calc	non
GC_HEAT1	initial gridcell total heat content	J/m^2
GC_HEAT2	post land cover change total heat content	J/m^2
GC_ICE1	initial gridcell total ice content	mm
GC_ICE2	post land cover change total ice content	mm
GC_LIQ1	initial gridcell total liq content	mm
GC_LIQ2	post landuse change gridcell total liq content	mm
GDD0	Growing degree days base 0C from planting	ddays
GDD020	Twenty year average of growing degree days base 0C from planting	ddays
GDD10	Growing degree days base 10C from planting	ddays
GDD1020	Twenty year average of growing degree days base 10C from planting	ddays
GDD8	Growing degree days base 8C from planting	ddays
GDD820	Twenty year average of growing degree days base 8C from planting	ddays
GDDHARV	Growing degree days (gdd) needed to harvest	ddays
GDDPLANT	Accumulated growing degree days past planting date for crop	ddays
GDDTSOI	Growing degree-days from planting (top two soil layers)	ddays
GPP	gross primary production	gC/m^2/s
GR	total growth respiration	gC/m^2/s
GRAINC	grain C	gC/m^2
GRAINC_TO_FOOD	grain C to food	gC/m^2/s
GRAINN	grain N	gN/m^2
GRESP_STORAGE	growth respiration storage	gC/m^2
GRESP_STORAGE_TO_XFER	growth respiration shift storage to transfer	gC/m^2/s
GRESP_XFER	growth respiration transfer	gC/m^2
GROSS_NMIN	gross rate of N mineralization	gN/m^2/s
H2OCAN	intercepted water	mm
H2OSFC	surface water depth	mm
H2OSNO	snow depth (liquid water)	mm
H2OSNO_TOP	mass of snow in top snow layer	kg/m2
H2OSOI	volumetric soil water (vegetated landunits only)	mm3/mm3
HBOT	canopy bottom	m
HC	heat content of soil/snow/lake	MJ/m2
HCSOI	soil heat content	MJ/m2
HEAT_FROM_AC	sensible heat flux put into canyon due to heat removed from air conditioning	W/m^2
HK	hydraulic conductivity (vegetated landunits only)	mm/s
HR	total heterotrophic respiration	gC/m^2/s
HR_vr	total vertically resolved heterotrophic respiration	gC/m^3/s
HTOP	canopy top	m
INIT_GPP	GPP flux before downregulation	gC/m^2/s
INT_SNOW	accumulated swe (vegetated landunits only)	mm
K_CWD	coarse woody debris potential loss coefficient	1/s
K_LITR1	litter 1 potential loss coefficient	1/s
K_LITR2	litter 2 potential loss coefficient	1/s
K_LITR3	litter 3 potential loss coefficient	1/s
K_NITR	K_NITR	1/s
K_NITR_H2O	K_NITR_H2O	unitless
K_NITR_PH	K_NITR_PH	unitless
K_NITR_T	K_NITR_T	unitless
K_SOIL1	soil 1 potential loss coefficient	1/s
K_SOIL2	soil 2 potential loss coefficient	1/s
K_SOIL3	soil 3 potential loss coefficient	1/s
K_SOIL4	soil 4 potential loss coefficient	1/s
K_atmosphere	atmosphere potential loss coefficient	1/s
LAISHA	shaded projected leaf area index	none
LAISUN	sunlit projected leaf area index	none
LAKEICEFRAC	lake layer ice mass fraction	unitless
LAKEICETHICK	thickness of lake ice (including physical expansion on freezing)	m
LAKE_SOILC	Soil carbon under lakes	gC/m3
LAND_UPTAKE	NEE minus LAND_USE_FLUX, negative for update	gC/m^2/s
LAND_USE_FLUX	total C emitted from land cover conversion and wood product pools	gC/m^2/s
LAYER_SAT_LAG	lagged saturation status of layer in unsat. zone	unitless
LEAFC	leaf C	gC/m^2
LEAFC_ALLOC	leaf C allocation	gC/m^2/s
LEAFC_LOSS	leaf C loss	gC/m^2/s
LEAFC_STORAGE	leaf C storage	gC/m^2
LEAFC_STORAGE_TO_XFER	leaf C shift storage to transfer	gC/m^2/s
LEAFC_TO_LITTER	leaf C litterfall	gC/m^2/s
LEAFC_XFER	leaf C transfer	gC/m^2
LEAFC_XFER_TO_LEAFC	leaf C growth from storage	gC/m^2/s
LEAFN	leaf N	gN/m^2
LEAFN_STORAGE	leaf N storage	gN/m^2
LEAFN_STORAGE_TO_XFER	leaf N shift storage to transfer	gN/m^2/s
LEAFN_TO_LITTER	leaf N litterfall	gN/m^2/s
LEAFN_TO_RETRANSN	leaf N to retranslocated N pool	gN/m^2/s
LEAFN_XFER	leaf N transfer	gN/m^2
LEAFN_XFER_TO_LEAFN	leaf N growth from storage	gN/m^2/s
LEAF_MR	leaf maintenance respiration	gC/m^2/s
LEAF_PROF	profile for litter C and N inputs from leaves	1/m
LFC2	conversion area fraction of BET and BDT that burned in this timestep	per timestep
LF_CONV_CFLUX	conversion carbon due to BET and BDT area decreasing	gC/m^2/s
LGSF	long growing season factor	proportion
LITFALL	litterfall (leaves and fine roots)	gC/m^2/s
LITFIRE	litter fire losses	gC/m^2/s
LITHR	litter heterotrophic respiration	gC/m^2/s
LITR1C	LITR1 C	gC/m^2
LITR1C_1m	LITR1 C to 1 meter	gC/m^2
LITR1C_30cm	LITR1 C to 30 cm	gC/m^2
LITR1C_TO_SOIL1C	decomp of litter 1 C to soil 1 C	gC/m^2/s
LITR1C_TO_SOIL1C_vr	decomp of litter 1 C to soil 1 C	gC/m^3/s
LITR1C_activelayer	LITR1 C in active layer	gC/m^2
LITR1C_vr	LITR1 C (vertically resolved)	gC/m^3
LITR1N	LITR1 C	gN/m^2
LITR1N_1m	LITR1 N to 1 meter	gN/m^2
LITR1N_30cm	LITR1 N to 30 cm	gN/m^2
LITR1N_TO_SOIL1N	decomp of litter 1 N to soil 1 N	gN/m^2/s
LITR1N_TO_SOIL1N_vr	decomp of litter 1 N to soil 1 N	gN/m^3/s
LITR1N_activelayer	LITR1 N in active layer	gN/m^2
LITR1N_vr	LITR1 N (vertically resolved)	gN/m^3
LITR1_HR_S1	Het. Resp. from litter 1	gC/m^2/s
LITR1_HR_S1_vr	Het. Resp. from litter 1	gC/m^3/s
LITR2C	LITR2 C	gC/m^2
LITR2C_1m	LITR2 C to 1 meter	gC/m^2
LITR2C_30cm	LITR2 C to 30 cm	gC/m^2
LITR2C_TO_SOIL1C	decomp of litter 2 C to soil 1 C	gC/m^2/s
LITR2C_TO_SOIL1C_vr	decomp of litter 2 C to soil 1 C	gC/m^3/s
LITR2C_TO_SOIL2C	decomp of litter 2 C to soil 2 C	gC/m^2/s
LITR2C_TO_SOIL2C_vr	decomp of litter 2 C to soil 2 C	gC/m^3/s
LITR2C_activelayer	LITR2 C in active layer	gC/m^2
LITR2C_vr	LITR2 C (vertically resolved)	gC/m^3
LITR2N	LITR2 C	gN/m^2
LITR2N_1m	LITR2 N to 1 meter	gN/m^2
LITR2N_30cm	LITR2 N to 30 cm	gN/m^2
LITR2N_TO_SOIL1N	decomp of litter 2 N to soil 1 N	gN/m^2/s
LITR2N_TO_SOIL1N_vr	decomp of litter 2 N to soil 1 N	gN/m^3/s
LITR2N_TO_SOIL2N	decomp of litter 2 N to soil 2 N	gN/m^2/s
LITR2N_TO_SOIL2N_vr	decomp of litter 2 N to soil 2 N	gN/m^3/s
LITR2N_activelayer	LITR2 N in active layer	gN/m^2
LITR2N_vr	LITR2 N (vertically resolved)	gN/m^3
LITR2_HR_S1	Het. Resp. from litter 2	gC/m^2/s
LITR2_HR_S1_vr	Het. Resp. from litter 2	gC/m^3/s
LITR2_HR_S2	Het. Resp. from litter 2	gC/m^2/s
LITR2_HR_S2_vr	Het. Resp. from litter 2	gC/m^3/s
LITR3C	LITR3 C	gC/m^2
LITR3C_1m	LITR3 C to 1 meter	gC/m^2
LITR3C_30cm	LITR3 C to 30 cm	gC/m^2
LITR3C_TO_SOIL2C	decomp of litter 3 C to soil 2 C	gC/m^2/s
LITR3C_TO_SOIL2C_vr	decomp of litter 3 C to soil 2 C	gC/m^3/s
LITR3C_TO_SOIL3C	decomp of litter 3 C to soil 3 C	gC/m^2/s
LITR3C_TO_SOIL3C_vr	decomp of litter 3 C to soil 3 C	gC/m^3/s
LITR3C_activelayer	LITR3 C in active layer	gC/m^2
LITR3C_vr	LITR3 C (vertically resolved)	gC/m^3
LITR3N	LITR3 C	gN/m^2
LITR3N_1m	LITR3 N to 1 meter	gN/m^2
LITR3N_30cm	LITR3 N to 30 cm	gN/m^2
LITR3N_TO_SOIL2N	decomp of litter 3 N to soil 2 N	gN/m^2/s
LITR3N_TO_SOIL2N_vr	decomp of litter 3 N to soil 2 N	gN/m^3/s
LITR3N_TO_SOIL3N	decomp of litter 3 N to soil 3 N	gN/m^2/s
LITR3N_TO_SOIL3N_vr	decomp of litter 3 N to soil 3 N	gN/m^3/s
LITR3N_activelayer	LITR3 N in active layer	gN/m^2
LITR3N_vr	LITR3 N (vertically resolved)	gN/m^3
LITR3_HR_S2	Het. Resp. from litter 3	gC/m^2/s
LITR3_HR_S2_vr	Het. Resp. from litter 3	gC/m^3/s
LITR3_HR_S3	Het. Resp. from litter 3	gC/m^2/s
LITR3_HR_S3_vr	Het. Resp. from litter 3	gC/m^3/s
LITTERC	litter C	gC/m^2
LITTERC_HR	litter C heterotrophic respiration	gC/m^2/s
LITTERC_LOSS	litter C loss	gC/m^2/s
LIVECROOTC	live coarse root C	gC/m^2
LIVECROOTC_STORAGE	live coarse root C storage	gC/m^2
LIVECROOTC_STORAGE_TO_XFER	live coarse root C shift storage to transfer	gC/m^2/s
LIVECROOTC_TO_DEADCROOTC	live coarse root C turnover	gC/m^2/s
LIVECROOTC_XFER	live coarse root C transfer	gC/m^2
LIVECROOTC_XFER_TO_LIVECROOTC	live coarse root C growth from storage	gC/m^2/s
LIVECROOTN	live coarse root N	gN/m^2
LIVECROOTN_STORAGE	live coarse root N storage	gN/m^2
LIVECROOTN_STORAGE_TO_XFER	live coarse root N shift storage to transfer	gN/m^2/s
LIVECROOTN_TO_DEADCROOTN	live coarse root N turnover	gN/m^2/s
LIVECROOTN_TO_RETRANSN	live coarse root N to retranslocated N pool	gN/m^2/s
LIVECROOTN_XFER	live coarse root N transfer	gN/m^2
LIVECROOTN_XFER_TO_LIVECROOTN	live coarse root N growth from storage	gN/m^2/s
LIVECROOT_MR	live coarse root maintenance respiration	gC/m^2/s
LIVESTEMC	live stem C	gC/m^2
LIVESTEMC_STORAGE	live stem C storage	gC/m^2
LIVESTEMC_STORAGE_TO_XFER	live stem C shift storage to transfer	gC/m^2/s
LIVESTEMC_TO_DEADSTEMC	live stem C turnover	gC/m^2/s
LIVESTEMC_XFER	live stem C transfer	gC/m^2
LIVESTEMC_XFER_TO_LIVESTEMC	live stem C growth from storage	gC/m^2/s
LIVESTEMN	live stem N	gN/m^2
LIVESTEMN_STORAGE	live stem N storage	gN/m^2
LIVESTEMN_STORAGE_TO_XFER	live stem N shift storage to transfer	gN/m^2/s
LIVESTEMN_TO_DEADSTEMN	live stem N turnover	gN/m^2/s
LIVESTEMN_TO_RETRANSN	live stem N to retranslocated N pool	gN/m^2/s
LIVESTEMN_XFER	live stem N transfer	gN/m^2
LIVESTEMN_XFER_TO_LIVESTEMN	live stem N growth from storage	gN/m^2/s
LIVESTEM_MR	live stem maintenance respiration	gC/m^2/s
LWdown	atmospheric longwave radiation	W/m^2
LWup	upwelling longwave radiation	W/m^2
MEG_2met_2s	MEGAN flux	kg/m2/sec
MEG_2met_nonatriene	MEGAN flux	kg/m2/sec
MEG_2met_s	MEGAN flux	kg/m2/sec
MEG_2met_styrene	MEGAN flux	kg/m2/sec
MEG_3met_3DCTT	MEGAN flux	kg/m2/sec
MEG_Ehsalate	MEGAN flux	kg/m2/sec
MEG_MBO_2m3e2ol	MEGAN flux	kg/m2/sec
MEG_MBO_3m2e1ol	MEGAN flux	kg/m2/sec
MEG_MBO_3m3e1ol	MEGAN flux	kg/m2/sec
MEG_Napthalene	MEGAN flux	kg/m2/sec
MEG_PPPP_2s	MEGAN flux	kg/m2/sec
MEG_acetaldehyde	MEGAN flux	kg/m2/sec
MEG_acetic_acid	MEGAN flux	kg/m2/sec
MEG_acetone	MEGAN flux	kg/m2/sec
MEG_acoradiene	MEGAN flux	kg/m2/sec
MEG_ammonia	MEGAN flux	kg/m2/sec
MEG_anisole	MEGAN flux	kg/m2/sec
MEG_aromadendrene	MEGAN flux	kg/m2/sec
MEG_benzaldehyde	MEGAN flux	kg/m2/sec
MEG_benzyl-acetate	MEGAN flux	kg/m2/sec
MEG_benzyl-alcohol	MEGAN flux	kg/m2/sec
MEG_bergamotene_a	MEGAN flux	kg/m2/sec
MEG_bergamotene_b	MEGAN flux	kg/m2/sec
MEG_bisabolene_a	MEGAN flux	kg/m2/sec
MEG_bisabolene_b	MEGAN flux	kg/m2/sec
MEG_bornene	MEGAN flux	kg/m2/sec
MEG_borneol	MEGAN flux	kg/m2/sec
MEG_bornyl_ACT	MEGAN flux	kg/m2/sec
MEG_bourbonene_b	MEGAN flux	kg/m2/sec
MEG_butanone_2	MEGAN flux	kg/m2/sec
MEG_butene	MEGAN flux	kg/m2/sec
MEG_cadinene_d	MEGAN flux	kg/m2/sec
MEG_cadinene_g	MEGAN flux	kg/m2/sec
MEG_camphene	MEGAN flux	kg/m2/sec
MEG_camphor	MEGAN flux	kg/m2/sec
MEG_carbon_2s	MEGAN flux	kg/m2/sec
MEG_carbon_monoxide	MEGAN flux	kg/m2/sec
MEG_carbonyl_s	MEGAN flux	kg/m2/sec
MEG_carene_3	MEGAN flux	kg/m2/sec
MEG_caryophyllene_b	MEGAN flux	kg/m2/sec
MEG_cedrene_a	MEGAN flux	kg/m2/sec
MEG_cedrol	MEGAN flux	kg/m2/sec
MEG_cineole_1_8	MEGAN flux	kg/m2/sec
MEG_copaene_a	MEGAN flux	kg/m2/sec
MEG_cubebene_a	MEGAN flux	kg/m2/sec
MEG_cubebene_b	MEGAN flux	kg/m2/sec
MEG_cymene_o	MEGAN flux	kg/m2/sec
MEG_cymene_p	MEGAN flux	kg/m2/sec
MEG_decanal	MEGAN flux	kg/m2/sec
MEG_diallyl_2s	MEGAN flux	kg/m2/sec
MEG_dodecene_1	MEGAN flux	kg/m2/sec
MEG_elemene_b	MEGAN flux	kg/m2/sec
MEG_estragole	MEGAN flux	kg/m2/sec
MEG_ethane	MEGAN flux	kg/m2/sec
MEG_ethanol	MEGAN flux	kg/m2/sec
MEG_ethene	MEGAN flux	kg/m2/sec
MEG_farnescene_a	MEGAN flux	kg/m2/sec
MEG_farnescene_b	MEGAN flux	kg/m2/sec
MEG_fenchene_a	MEGAN flux	kg/m2/sec
MEG_fenchone	MEGAN flux	kg/m2/sec
MEG_formaldehyde	MEGAN flux	kg/m2/sec
MEG_formic_acid	MEGAN flux	kg/m2/sec
MEG_geranyl_acetone	MEGAN flux	kg/m2/sec
MEG_germacrene_B	MEGAN flux	kg/m2/sec
MEG_germacrene_D	MEGAN flux	kg/m2/sec
MEG_gurjunene_b	MEGAN flux	kg/m2/sec
MEG_heptanal	MEGAN flux	kg/m2/sec
MEG_heptane	MEGAN flux	kg/m2/sec
MEG_heptanone	MEGAN flux	kg/m2/sec
MEG_hexanal	MEGAN flux	kg/m2/sec
MEG_hexane	MEGAN flux	kg/m2/sec
MEG_hexanol_1	MEGAN flux	kg/m2/sec
MEG_hexenal_c3	MEGAN flux	kg/m2/sec
MEG_hexenal_t2	MEGAN flux	kg/m2/sec
MEG_hexenol_c3	MEGAN flux	kg/m2/sec
MEG_hexenyl_ACT_c3	MEGAN flux	kg/m2/sec
MEG_homosalate	MEGAN flux	kg/m2/sec
MEG_humulene_a	MEGAN flux	kg/m2/sec
MEG_humulene_g	MEGAN flux	kg/m2/sec
MEG_hydrogen_cyanide	MEGAN flux	kg/m2/sec
MEG_hydrogen_s	MEGAN flux	kg/m2/sec
MEG_indole	MEGAN flux	kg/m2/sec
MEG_ionone_b	MEGAN flux	kg/m2/sec
MEG_ipsenol	MEGAN flux	kg/m2/sec
MEG_isolongifolene	MEGAN flux	kg/m2/sec
MEG_isoprene	MEGAN flux	kg/m2/sec
MEG_jasmone	MEGAN flux	kg/m2/sec
MEG_limonene	MEGAN flux	kg/m2/sec
MEG_linalool	MEGAN flux	kg/m2/sec
MEG_linalool_OXD_c	MEGAN flux	kg/m2/sec
MEG_linalool_OXD_t	MEGAN flux	kg/m2/sec
MEG_longifolene	MEGAN flux	kg/m2/sec
MEG_longipinene	MEGAN flux	kg/m2/sec
MEG_met_benzoate	MEGAN flux	kg/m2/sec
MEG_met_bromide	MEGAN flux	kg/m2/sec
MEG_met_chloride	MEGAN flux	kg/m2/sec
MEG_met_heptenone	MEGAN flux	kg/m2/sec
MEG_met_iodide	MEGAN flux	kg/m2/sec
MEG_met_jasmonate	MEGAN flux	kg/m2/sec
MEG_met_mercaptan	MEGAN flux	kg/m2/sec
MEG_met_propenyl_2s	MEGAN flux	kg/m2/sec
MEG_met_salicylate	MEGAN flux	kg/m2/sec
MEG_meta-cymenene	MEGAN flux	kg/m2/sec
MEG_methane	MEGAN flux	kg/m2/sec
MEG_methanol	MEGAN flux	kg/m2/sec
MEG_muurolene_a	MEGAN flux	kg/m2/sec
MEG_muurolene_g	MEGAN flux	kg/m2/sec
MEG_myrcene	MEGAN flux	kg/m2/sec
MEG_myrtenal	MEGAN flux	kg/m2/sec
MEG_nerolidol_c	MEGAN flux	kg/m2/sec
MEG_nerolidol_t	MEGAN flux	kg/m2/sec
MEG_neryl_acetone	MEGAN flux	kg/m2/sec
MEG_nitric_OXD	MEGAN flux	kg/m2/sec
MEG_nitrous_OXD	MEGAN flux	kg/m2/sec
MEG_nonanal	MEGAN flux	kg/m2/sec
MEG_nonenal	MEGAN flux	kg/m2/sec
MEG_ocimene_al	MEGAN flux	kg/m2/sec
MEG_ocimene_c_b	MEGAN flux	kg/m2/sec
MEG_ocimene_t_b	MEGAN flux	kg/m2/sec
MEG_octanal	MEGAN flux	kg/m2/sec
MEG_octanol	MEGAN flux	kg/m2/sec
MEG_octenol_1e3ol	MEGAN flux	kg/m2/sec
MEG_oxopentanal	MEGAN flux	kg/m2/sec
MEG_pentanal	MEGAN flux	kg/m2/sec
MEG_pentane	MEGAN flux	kg/m2/sec
MEG_phellandrene_a	MEGAN flux	kg/m2/sec
MEG_phellandrene_b	MEGAN flux	kg/m2/sec
MEG_phenyl_CCO	MEGAN flux	kg/m2/sec
MEG_pinene_a	MEGAN flux	kg/m2/sec
MEG_pinene_b	MEGAN flux	kg/m2/sec
MEG_piperitone	MEGAN flux	kg/m2/sec
MEG_propane	MEGAN flux	kg/m2/sec
MEG_propene	MEGAN flux	kg/m2/sec
MEG_pyruvic_acid	MEGAN flux	kg/m2/sec
MEG_sabinene	MEGAN flux	kg/m2/sec
MEG_selinene_b	MEGAN flux	kg/m2/sec
MEG_selinene_d	MEGAN flux	kg/m2/sec
MEG_terpinene_a	MEGAN flux	kg/m2/sec
MEG_terpinene_g	MEGAN flux	kg/m2/sec
MEG_terpineol_4	MEGAN flux	kg/m2/sec
MEG_terpineol_a	MEGAN flux	kg/m2/sec
MEG_terpinolene	MEGAN flux	kg/m2/sec
MEG_terpinyl_ACT_a	MEGAN flux	kg/m2/sec
MEG_tetradecene_1	MEGAN flux	kg/m2/sec
MEG_thujene_a	MEGAN flux	kg/m2/sec
MEG_thujone_a	MEGAN flux	kg/m2/sec
MEG_thujone_b	MEGAN flux	kg/m2/sec
MEG_toluene	MEGAN flux	kg/m2/sec
MEG_tricyclene	MEGAN flux	kg/m2/sec
MEG_verbenene	MEGAN flux	kg/m2/sec
MR	maintenance respiration	gC/m^2/s
M_CWDC_TO_FIRE	 	gC/m^2
M_CWDC_TO_FIRE_vr	 	gC/m^3
M_CWDN_TO_FIRE	 	gC/m^2
M_CWDN_TO_FIRE_vr	 	gC/m^3
M_DEADCROOTC_STORAGE_TO_LITTER	dead coarse root C storage mortality	gC/m^2/s
M_DEADCROOTC_STORAGE_TO_LITTER_FIRE	dead coarse root C storage fire mortality to litter	gC/m^2/s
M_DEADCROOTC_TO_LITTER	dead coarse root C mortality	gC/m^2/s
M_DEADCROOTC_XFER_TO_LITTER	dead coarse root C transfer mortality	gC/m^2/s
M_DEADCROOTN_STORAGE_TO_FIRE	dead coarse root N storage fire loss	gN/m^2/s
M_DEADCROOTN_STORAGE_TO_LITTER	dead coarse root N storage mortality	gN/m^2/s
M_DEADCROOTN_TO_FIRE	dead coarse root N fire loss	gN/m^2/s
M_DEADCROOTN_TO_LITTER	dead coarse root N mortality	gN/m^2/s
M_DEADCROOTN_TO_LITTER_FIRE	dead coarse root N fire mortality to litter	gN/m^2/s
M_DEADCROOTN_XFER_TO_FIRE	dead coarse root N transfer fire loss	gN/m^2/s
M_DEADCROOTN_XFER_TO_LITTER	dead coarse root N transfer mortality	gN/m^2/s
M_DEADROOTC_STORAGE_TO_FIRE	dead root C storage fire loss	gC/m^2/s
M_DEADROOTC_STORAGE_TO_LITTER_FIRE	dead root C storage fire mortality to litter	gC/m^2/s
M_DEADROOTC_TO_FIRE	dead root C fire loss	gC/m^2/s
M_DEADROOTC_TO_LITTER_FIRE	dead root C fire mortality to litter	gC/m^2/s
M_DEADROOTC_XFER_TO_FIRE	dead root C transfer fire loss	gC/m^2/s
M_DEADROOTC_XFER_TO_LITTER_FIRE	dead root C transfer fire mortality to litter	gC/m^2/s
M_DEADSTEMC_STORAGE_TO_FIRE	dead stem C storage fire loss	gC/m^2/s
M_DEADSTEMC_STORAGE_TO_LITTER	dead stem C storage mortality	gC/m^2/s
M_DEADSTEMC_STORAGE_TO_LITTER_FIRE	dead stem C storage fire mortality to litter	gC/m^2/s
M_DEADSTEMC_TO_FIRE	dead stem C fire loss	gC/m^2/s
M_DEADSTEMC_TO_LITTER	dead stem C mortality	gC/m^2/s
M_DEADSTEMC_TO_LITTER_FIRE	dead stem C fire mortality to litter	gC/m^2/s
M_DEADSTEMC_XFER_TO_FIRE	dead stem C transfer fire loss	gC/m^2/s
M_DEADSTEMC_XFER_TO_LITTER	dead stem C transfer mortality	gC/m^2/s
M_DEADSTEMC_XFER_TO_LITTER_FIRE	dead stem C transfer fire mortality to litter	gC/m^2/s
M_DEADSTEMN_STORAGE_TO_FIRE	dead stem N storage fire loss	gN/m^2/s
M_DEADSTEMN_STORAGE_TO_LITTER	dead stem N storage mortality	gN/m^2/s
M_DEADSTEMN_TO_FIRE	dead stem N fire loss	gN/m^2/s
M_DEADSTEMN_TO_LITTER	dead stem N mortality	gN/m^2/s
M_DEADSTEMN_TO_LITTER_FIRE	dead stem N fire mortality to litter	gN/m^2/s
M_DEADSTEMN_XFER_TO_FIRE	dead stem N transfer fire loss	gN/m^2/s
M_DEADSTEMN_XFER_TO_LITTER	dead stem N transfer mortality	gN/m^2/s
M_FROOTC_STORAGE_TO_FIRE	fine root C storage fire loss	gC/m^2/s
M_FROOTC_STORAGE_TO_LITTER	fine root C storage mortality	gC/m^2/s
M_FROOTC_STORAGE_TO_LITTER_FIRE	fine root C storage fire mortality to litter	gC/m^2/s
M_FROOTC_TO_FIRE	fine root C fire loss	gC/m^2/s
M_FROOTC_TO_LITTER	fine root C mortality	gC/m^2/s
M_FROOTC_TO_LITTER_FIRE	fine root C fire mortality to litter	gC/m^2/s
M_FROOTC_XFER_TO_FIRE	fine root C transfer fire loss	gC/m^2/s
M_FROOTC_XFER_TO_LITTER	fine root C transfer mortality	gC/m^2/s
M_FROOTC_XFER_TO_LITTER_FIRE	fine root C transfer fire mortality to litter	gC/m^2/s
M_FROOTN_STORAGE_TO_FIRE	fine root N storage fire loss	gN/m^2/s
M_FROOTN_STORAGE_TO_LITTER	fine root N storage mortality	gN/m^2/s
M_FROOTN_TO_FIRE	fine root N fire loss	gN/m^2/s
M_FROOTN_TO_LITTER	fine root N mortality	gN/m^2/s
M_FROOTN_XFER_TO_FIRE	fine root N transfer fire loss	gN/m^2/s
M_FROOTN_XFER_TO_LITTER	fine root N transfer mortality	gN/m^2/s
M_GRESP_STORAGE_TO_FIRE	growth respiration storage fire loss	gC/m^2/s
M_GRESP_STORAGE_TO_LITTER	growth respiration storage mortality	gC/m^2/s
M_GRESP_STORAGE_TO_LITTER_FIRE	growth respiration storage fire mortality to litter	gC/m^2/s
M_GRESP_XFER_TO_FIRE	growth respiration transfer fire loss	gC/m^2/s
M_GRESP_XFER_TO_LITTER	growth respiration transfer mortality	gC/m^2/s
M_GRESP_XFER_TO_LITTER_FIRE	growth respiration transfer fire mortality to litter	gC/m^2/s
M_LEAFC_STORAGE_TO_FIRE	leaf C storage fire loss	gC/m^2/s
M_LEAFC_STORAGE_TO_LITTER	leaf C storage mortality	gC/m^2/s
M_LEAFC_STORAGE_TO_LITTER_FIRE	leaf C fire mortality to litter	gC/m^2/s
M_LEAFC_TO_FIRE	leaf C fire loss	gC/m^2/s
M_LEAFC_TO_LITTER	leaf C mortality	gC/m^2/s
M_LEAFC_TO_LITTER_FIRE	leaf C fire mortality to litter	gC/m^2/s
M_LEAFC_XFER_TO_FIRE	leaf C transfer fire loss	gC/m^2/s
M_LEAFC_XFER_TO_LITTER	leaf C transfer mortality	gC/m^2/s
M_LEAFC_XFER_TO_LITTER_FIRE	leaf C transfer fire mortality to litter	gC/m^2/s
M_LEAFN_STORAGE_TO_FIRE	leaf N storage fire loss	gN/m^2/s
M_LEAFN_STORAGE_TO_LITTER	leaf N storage mortality	gN/m^2/s
M_LEAFN_TO_FIRE	leaf N fire loss	gN/m^2/s
M_LEAFN_TO_LITTER	leaf N mortality	gN/m^2/s
M_LEAFN_XFER_TO_FIRE	leaf N transfer fire loss	gN/m^2/s
M_LEAFN_XFER_TO_LITTER	leaf N transfer mortality	gN/m^2/s
M_LITR1C_TNDNCY_VERT_TRANSPORT	 	gC/m^2
M_LITR1C_TO_FIRE	 	gC/m^2
M_LITR1C_TO_FIRE_vr	 	gC/m^3
M_LITR1C_TO_LEACHING	 	gC/m^2
M_LITR1N_TNDNCY_VERT_TRANSPORT	 	gN/m^2
M_LITR1N_TO_FIRE	 	gC/m^2
M_LITR1N_TO_FIRE_vr	 	gC/m^3
M_LITR1N_TO_LEACHING	 	gN/m^2
M_LITR2C_TNDNCY_VERT_TRANSPORT	 	gC/m^2
M_LITR2C_TO_FIRE	 	gC/m^2
M_LITR2C_TO_FIRE_vr	 	gC/m^3
M_LITR2C_TO_LEACHING	 	gC/m^2
M_LITR2N_TNDNCY_VERT_TRANSPORT	 	gN/m^2
M_LITR2N_TO_FIRE	 	gC/m^2
M_LITR2N_TO_FIRE_vr	 	gC/m^3
M_LITR2N_TO_LEACHING	 	gN/m^2
M_LITR3C_TNDNCY_VERT_TRANSPORT	 	gC/m^2
M_LITR3C_TO_FIRE	 	gC/m^2
M_LITR3C_TO_FIRE_vr	 	gC/m^3
M_LITR3C_TO_LEACHING	 	gC/m^2
M_LITR3N_TNDNCY_VERT_TRANSPORT	 	gN/m^2
M_LITR3N_TO_FIRE	 	gC/m^2
M_LITR3N_TO_FIRE_vr	 	gC/m^3
M_LITR3N_TO_LEACHING	 	gN/m^2
M_LIVECROOTC_STORAGE_TO_LITTER	live coarse root C storage mortality	gC/m^2/s
M_LIVECROOTC_STORAGE_TO_LITTER_FIRE	live coarse root C fire mortality to litter	gC/m^2/s
M_LIVECROOTC_TO_LITTER	live coarse root C mortality	gC/m^2/s
M_LIVECROOTC_XFER_TO_LITTER	live coarse root C transfer mortality	gC/m^2/s
M_LIVECROOTN_STORAGE_TO_FIRE	live coarse root N storage fire loss	gN/m^2/s
M_LIVECROOTN_STORAGE_TO_LITTER	live coarse root N storage mortality	gN/m^2/s
M_LIVECROOTN_TO_FIRE	live coarse root N fire loss	gN/m^2/s
M_LIVECROOTN_TO_LITTER	live coarse root N mortality	gN/m^2/s
M_LIVECROOTN_XFER_TO_FIRE	live coarse root N transfer fire loss	gN/m^2/s
M_LIVECROOTN_XFER_TO_LITTER	live coarse root N transfer mortality	gN/m^2/s
M_LIVEROOTC_STORAGE_TO_FIRE	live root C storage fire loss	gC/m^2/s
M_LIVEROOTC_STORAGE_TO_LITTER_FIRE	live root C storage fire mortality to litter	gC/m^2/s
M_LIVEROOTC_TO_DEADROOTC_FIRE	live root C fire mortality to dead root C	gC/m^2/s
M_LIVEROOTC_TO_FIRE	live root C fire loss	gC/m^2/s
M_LIVEROOTC_TO_LITTER_FIRE	live root C fire mortality to litter	gC/m^2/s
M_LIVEROOTC_XFER_TO_FIRE	live root C transfer fire loss	gC/m^2/s
M_LIVEROOTC_XFER_TO_LITTER_FIRE	live root C transfer fire mortality to litter	gC/m^2/s
M_LIVESTEMC_STORAGE_TO_FIRE	live stem C storage fire loss	gC/m^2/s
M_LIVESTEMC_STORAGE_TO_LITTER	live stem C storage mortality	gC/m^2/s
M_LIVESTEMC_STORAGE_TO_LITTER_FIRE	live stem C storage fire mortality to litter	gC/m^2/s
M_LIVESTEMC_TO_DEADSTEMC_FIRE	live stem C fire mortality to dead stem C	gC/m^2/s
M_LIVESTEMC_TO_FIRE	live stem C fire loss	gC/m^2/s
M_LIVESTEMC_TO_LITTER	live stem C mortality	gC/m^2/s
M_LIVESTEMC_TO_LITTER_FIRE	live stem C fire mortality to litter	gC/m^2/s
M_LIVESTEMC_XFER_TO_FIRE	live stem C transfer fire loss	gC/m^2/s
M_LIVESTEMC_XFER_TO_LITTER	live stem C transfer mortality	gC/m^2/s
M_LIVESTEMC_XFER_TO_LITTER_FIRE	live stem C transfer fire mortality to litter	gC/m^2/s
M_LIVESTEMN_STORAGE_TO_FIRE	live stem N storage fire loss	gN/m^2/s
M_LIVESTEMN_STORAGE_TO_LITTER	live stem N storage mortality	gN/m^2/s
M_LIVESTEMN_TO_FIRE	live stem N fire loss	gN/m^2/s
M_LIVESTEMN_TO_LITTER	live stem N mortality	gN/m^2/s
M_LIVESTEMN_XFER_TO_FIRE	live stem N transfer fire loss	gN/m^2/s
M_LIVESTEMN_XFER_TO_LITTER	live stem N transfer mortality	gN/m^2/s
M_RETRANSN_TO_FIRE	retranslocated N pool fire loss	gN/m^2/s
M_RETRANSN_TO_LITTER	retranslocated N pool mortality	gN/m^2/s
M_SOIL1C_TNDNCY_VERT_TRANSPORT	 	gC/m^2
M_SOIL1C_TO_LEACHING	 	gC/m^2
M_SOIL1N_TNDNCY_VERT_TRANSPORT	 	gN/m^2
M_SOIL1N_TO_LEACHING	 	gN/m^2
M_SOIL2C_TNDNCY_VERT_TRANSPORT	 	gC/m^2
M_SOIL2C_TO_LEACHING	 	gC/m^2
M_SOIL2N_TNDNCY_VERT_TRANSPORT	 	gN/m^2
M_SOIL2N_TO_LEACHING	 	gN/m^2
M_SOIL3C_TNDNCY_VERT_TRANSPORT	 	gC/m^2
M_SOIL3C_TO_LEACHING	 	gC/m^2
M_SOIL3N_TNDNCY_VERT_TRANSPORT	 	gN/m^2
M_SOIL3N_TO_LEACHING	 	gN/m^2
M_SOIL4C_TNDNCY_VERT_TRANSPORT	 	gC/m^2
M_SOIL4C_TO_LEACHING	 	gC/m^2
M_SOIL4N_TNDNCY_VERT_TRANSPORT	 	gN/m^2
M_SOIL4N_TO_LEACHING	 	gN/m^2
M_atmosphereC_TNDNCY_VERT_TRANSPORT	 	gC/m^2
M_atmosphereC_TO_LEACHING	 	gC/m^2
M_atmosphereN_TNDNCY_VERT_TRANSPORT	 	gN/m^2
M_atmosphereN_TO_LEACHING	 	gN/m^2
NBP	net biome production, includes fire, landuse, and harvest flux, positive for sink	gC/m^2/s
NDEPLOY	total N deployed in new growth	gN/m^2/s
NDEP_PROF	profile for atmospheric N deposition	1/m
NDEP_TO_SMINN	atmospheric N deposition to soil mineral N	gN/m^2/s
NEE	net ecosystem exchange of carbon, includes fire, landuse, harvest, and hrv_xsmrpool flux, positive for source	gC/m^2/s
NEM	Gridcell net adjustment to NEE passed to atm. for methane production	gC/m2/s
NEP	net ecosystem production, excludes fire, landuse, and harvest flux, positive for sink	gC/m^2/s
NET_NMIN	net rate of N mineralization	gN/m^2/s
NFIRE	timestep fire counts valid only in Reg.C	counts/km2/timestep
NFIXATION_PROF	profile for biological N fixation	1/m
NFIX_TO_SMINN	symbiotic/asymbiotic N fixation to soil mineral N	gN/m^2/s
NPOOL	temporary plant N pool	gN/m^2
NPOOL_TO_DEADCROOTN	allocation to dead coarse root N	gN/m^2/s
NPOOL_TO_DEADCROOTN_STORAGE	allocation to dead coarse root N storage	gN/m^2/s
NPOOL_TO_DEADSTEMN	allocation to dead stem N	gN/m^2/s
NPOOL_TO_DEADSTEMN_STORAGE	allocation to dead stem N storage	gN/m^2/s
NPOOL_TO_FROOTN	allocation to fine root N	gN/m^2/s
NPOOL_TO_FROOTN_STORAGE	allocation to fine root N storage	gN/m^2/s
NPOOL_TO_LEAFN	allocation to leaf N	gN/m^2/s
NPOOL_TO_LEAFN_STORAGE	allocation to leaf N storage	gN/m^2/s
NPOOL_TO_LIVECROOTN	allocation to live coarse root N	gN/m^2/s
NPOOL_TO_LIVECROOTN_STORAGE	allocation to live coarse root N storage	gN/m^2/s
NPOOL_TO_LIVESTEMN	allocation to live stem N	gN/m^2/s
NPOOL_TO_LIVESTEMN_STORAGE	allocation to live stem N storage	gN/m^2/s
NPP	net primary production	gC/m^2/s
N_ALLOMETRY	N allocation index	none
O2STRESS_SAT	Ratio of oxygen available to demanded for non-inundated area	unitless
O2STRESS_UNSAT	Ratio of oxygen available to demanded for inundated / lake area	unitless
O2_AERE_DEPTH_SAT	O2 aerenchyma diffusion into soil for inundated / lake area	mol/m3/s
O2_AERE_DEPTH_UNSAT	O2 aerenchyma diffusion into soil for non-inundated area	mol/m3/s
O2_DECOMP_DEPTH_SAT	O2 consumption from HR and AR for inundated / lake area	mol/m3/s
O2_DECOMP_DEPTH_UNSAT	O2 consumption from HR and AR for non-inundated area	mol/m3/s
OCDEP	total OC deposition (dry+wet) from atmosphere	kg/m^2/s
OFFSET_COUNTER	offset days counter	days
OFFSET_FDD	offset freezing degree days counter	C degree-days
OFFSET_FLAG	offset flag	none
OFFSET_SWI	offset soil water index	none
ONSET_COUNTER	onset days counter	days
ONSET_FDD	onset freezing degree days counter	C degree-days
ONSET_FLAG	onset flag	none
ONSET_GDD	onset growing degree days	C degree-days
ONSET_GDDFLAG	onset flag for growing degree day sum	none
ONSET_SWI	onset soil water index	none
O_SCALAR	fraction by which decomposition is reduced due to anoxia	unitless
PAR240_shade	shade PAR (240 hrs)	umol/m2/s
PAR240_sun	sunlit PAR (240 hrs)	umol/m2/s
PAR24_shade	shade PAR (24 hrs)	umol/m2/s
PAR24_sun	sunlit PAR (24 hrs)	umol/m2/s
PARVEGLN	absorbed par by vegetation at local noon	W/m^2
PAR_shade	shade PAR	umol/m2/s
PAR_sun	sunlit PAR	umol/m2/s
PBOT	atmospheric pressure	Pa
PCH4	atmospheric partial pressure of CH4	Pa
PCO2	atmospheric partial pressure of CO2	Pa
PFT_CTRUNC	pft-level sink for C truncation	gC/m^2
PFT_FIRE_CLOSS	total pft-level fire C loss for non-peat fires outside land-type converted region	gC/m^2/s
PFT_FIRE_NLOSS	total pft-level fire N loss	gN/m^2/s
PFT_NTRUNC	pft-level sink for N truncation	gN/m^2
PLANT_CALLOC	total allocated C flux	gC/m^2/s
PLANT_NALLOC	total allocated N flux	gN/m^2/s
PLANT_NDEMAND	N flux required to support initial GPP	gN/m^2/s
POTENTIAL_IMMOB	potential N immobilization	gN/m^2/s
POT_F_DENIT	potential denitrification flux	gN/m^3/s
POT_F_NIT	potential nitrification flux	gN/m^3/s
PREV_DAYL	daylength from previous timestep	s
PREV_FROOTC_TO_LITTER	previous timestep froot C litterfall flux	gC/m^2/s
PREV_LEAFC_TO_LITTER	previous timestep leaf C litterfall flux	gC/m^2/s
PROD100C	100-yr wood product C	gC/m^2
PROD100C_LOSS	loss from 100-yr wood product pool	gC/m^2/s
PROD100N	100-yr wood product N	gN/m^2
PROD100N_LOSS	loss from 100-yr wood product pool	gN/m^2/s
PROD10C	10-yr wood product C	gC/m^2
PROD10C_LOSS	loss from 10-yr wood product pool	gC/m^2/s
PROD10N	10-yr wood product N	gN/m^2
PROD10N_LOSS	loss from 10-yr wood product pool	gN/m^2/s
PRODUCT_CLOSS	total carbon loss from wood product pools	gC/m^2/s
PRODUCT_NLOSS	total N loss from wood product pools	gN/m^2/s
PSNSHA	shaded leaf photosynthesis	umolCO2/m^2/s
PSNSHADE_TO_CPOOL	C fixation from shaded canopy	gC/m^2/s
PSNSUN	sunlit leaf photosynthesis	umolCO2/m^2/s
PSNSUN_TO_CPOOL	C fixation from sunlit canopy	gC/m^2/s
PSurf	surface pressure	Pa
Q2M	2m specific humidity	kg/kg
QBOT	atmospheric specific humidity	kg/kg
QCHARGE	aquifer recharge rate (vegetated landunits only)	mm/s
QDRAI	sub-surface drainage	mm/s
QDRAI_PERCH	perched wt drainage	mm/s
QDRAI_XS	saturation excess drainage	mm/s
QDRIP	throughfall	mm/s
QFLOOD	runoff from river flooding	mm/s
QFLX_DEW_GRND	ground surface dew formation	mm H2O/s
QFLX_DEW_SNOW	surface dew added to snow pacK	mm H2O/s
QFLX_EVAP_GRND	ground surface evaporation	mm H2O/s
QFLX_EVAP_TOT	qflx_evap_soi + qflx_evap_can + qflx_tran_veg	mm H2O/s
QFLX_EVAP_VEG	vegetation evaporation	mm H2O/s
QFLX_ICE_DYNBAL	ice dynamic land cover change conversion runoff flux	mm/s
QFLX_LIQ_DYNBAL	liq dynamic land cover change conversion runoff flux	mm/s
QFLX_RAIN_GRND	rain on ground after interception	mm H2O/s
QFLX_SNOW_GRND	snow on ground after interception	mm H2O/s
QFLX_SUB_SNOW	sublimation rate from snow pack	mm H2O/s
QH2OSFC	surface water runoff	mm/s
QICE	ice growth/melt	mm/s
QICE_FORC	qice forcing sent to GLC	mm/s
QICE_FRZ	ice growth	mm/s
QICE_MELT	ice melt	mm/s
QINFL	infiltration	mm/s
QINTR	interception	mm/s
QIRRIG	water added through irrigation	mm/s
QOVER	surface runoff	mm/s
QOVER_LAG	time-lagged surface runoff for soil columns	mm/s
QRGWL	surface runoff at glaciers (liquid only), wetlands, lakes	mm/s
QRUNOFF	total liquid runoff (does not include QSNWCPICE)	mm/s
QRUNOFF_NODYNLNDUSE	total liquid runoff (does not include QSNWCPICE) not including correction for land use change	mm/s
QRUNOFF_R	Rural total runoff	mm/s
QRUNOFF_U	Urban total runoff	mm/s
QSNOFRZ	column-integrated snow freezing rate	kg/m2/s
QSNOMELT	snow melt	mm/s
QSNWCPICE	excess snowfall due to snow capping	mm/s
QSNWCPICE_NODYNLNDUSE	excess snowfall due to snow capping not including correction for land use change	mm H2O/s
QSNWCPLIQ	excess rainfall due to snow capping	mm H2O/s
QSOIL	Ground evaporation (soil/snow evaporation + soil/snow sublimation - dew)	mm/s
QTOPSOIL	water input to surface	mm/s
QVEGE	canopy evaporation	mm/s
QVEGT	canopy transpiration	mm/s
Qair	atmospheric specific humidity	kg/kg
Qanth	anthropogenic heat flux	W/m^2
Qh	sensible heat	W/m^2
Qle	total evaporation	W/m^2
Qstor	storage heat flux (includes snowmelt)	W/m^2
Qtau	momentum flux	kg/m/s^2
RAIN	atmospheric rain	mm/s
RAM1	aerodynamical resistance	s/m
RAM_LAKE	aerodynamic resistance for momentum (lakes only)	s/m
RC13_CANAIR	C13/C(12+13) for canopy air	proportion
RC13_PSNSHA	C13/C(12+13) for shaded photosynthesis	proportion
RC13_PSNSUN	C13/C(12+13) for sunlit photosynthesis	proportion
RETRANSN	plant pool of retranslocated N	gN/m^2
RETRANSN_TO_NPOOL	deployment of retranslocated N	gN/m^2/s
RH	atmospheric relative humidity	%
RH2M	2m relative humidity	%
RH2M_R	Rural 2m specific humidity	%
RH2M_U	Urban 2m relative humidity	%
RHAF	fractional humidity of canopy air	fraction
RH_LEAF	fractional humidity at leaf surface	fraction
ROOTFR	fraction of roots in each soil layer	proportion
ROOTR	effective fraction of roots in each soil layer	proportion
ROOTR_COLUMN	effective fraction of roots in each soil layer	proportion
RR	root respiration (fine root MR + total root GR)	gC/m^2/s
RRESIS	root resistance in each soil layer	proportion
RSSHA	shaded leaf stomatal resistance	s/m
RSSUN	sunlit leaf stomatal resistance	s/m
Rainf	atmospheric rain	mm/s
Rnet	net radiation	W/m^2
SABG	solar rad absorbed by ground	W/m^2
SABG_PEN	Rural solar rad penetrating top soil or snow layer	watt/m^2
SABV	solar rad absorbed by veg	W/m^2
SEEDC	pool for seeding new PFTs	gC/m^2
SEEDN	pool for seeding new PFTs	gN/m^2
SIF	seasonal inundation factor calculated for sat. CH4 prod. (non-lake)	unitless
SMINN	soil mineral N	gN/m^3
SMINN_LEACHED	soil mineral N pool loss to leaching	gN/m^3/s
SMINN_TO_DENIT_EXCESS	denitrification from excess mineral N pool	gN/m^3/s
SMINN_TO_DENIT_L1S1	denitrification for decomp. of litter 1to SOIL1	gN/m^2
SMINN_TO_DENIT_L1S1_vr	denitrification for decomp. of litter 1to SOIL1	gN/m^3
SMINN_TO_DENIT_L2S1	denitrification for decomp. of litter 2to SOIL1	gN/m^2
SMINN_TO_DENIT_L2S1_vr	denitrification for decomp. of litter 2to SOIL1	gN/m^3
SMINN_TO_DENIT_L2S2	denitrification for decomp. of litter 2to SOIL2	gN/m^2
SMINN_TO_DENIT_L2S2_vr	denitrification for decomp. of litter 2to SOIL2	gN/m^3
SMINN_TO_DENIT_L3S2	denitrification for decomp. of litter 3to SOIL2	gN/m^2
SMINN_TO_DENIT_L3S2_vr	denitrification for decomp. of litter 3to SOIL2	gN/m^3
SMINN_TO_DENIT_L3S3	denitrification for decomp. of litter 3to SOIL3	gN/m^2
SMINN_TO_DENIT_L3S3_vr	denitrification for decomp. of litter 3to SOIL3	gN/m^3
SMINN_TO_DENIT_S1S2	denitrification for decomp. of soil 1to SOIL2	gN/m^2
SMINN_TO_DENIT_S1S2_vr	denitrification for decomp. of soil 1to SOIL2	gN/m^3
SMINN_TO_DENIT_S1S3	denitrification for decomp. of soil 1to SOIL3	gN/m^2
SMINN_TO_DENIT_S1S3_vr	denitrification for decomp. of soil 1to SOIL3	gN/m^3
SMINN_TO_DENIT_S2S1	denitrification for decomp. of soil 2to SOIL1	gN/m^2
SMINN_TO_DENIT_S2S1_vr	denitrification for decomp. of soil 2to SOIL1	gN/m^3
SMINN_TO_DENIT_S2S3	denitrification for decomp. of soil 2to SOIL3	gN/m^2
SMINN_TO_DENIT_S2S3_vr	denitrification for decomp. of soil 2to SOIL3	gN/m^3
SMINN_TO_DENIT_S3S1	denitrification for decomp. of soil 3to SOIL1	gN/m^2
SMINN_TO_DENIT_S3S1_vr	denitrification for decomp. of soil 3to SOIL1	gN/m^3
SMINN_TO_DENIT_S3S4	denitrification for decomp. of soil 3to SOIL4	gN/m^2
SMINN_TO_DENIT_S3S4_vr	denitrification for decomp. of soil 3to SOIL4	gN/m^3
SMINN_TO_DENIT_S4	denitrification for decomp. of soil 4to atmosphere	gN/m^2
SMINN_TO_DENIT_S4_vr	denitrification for decomp. of soil 4to atmosphere	gN/m^3
SMINN_TO_NPOOL	deployment of soil mineral N uptake	gN/m^2/s
SMINN_TO_PLANT	plant uptake of soil mineral N	gN/m^2/s
SMINN_TO_SOIL1N_L1	mineral N flux for decomp. of LITR1	gN/m^2/s
SMINN_TO_SOIL1N_L1_vr	mineral N flux for decomp. of LITR1	gN/m^3/s
SMINN_TO_SOIL1N_L2	mineral N flux for decomp. of LITR2	gN/m^2/s
SMINN_TO_SOIL1N_L2_vr	mineral N flux for decomp. of LITR2	gN/m^3/s
SMINN_TO_SOIL1N_S2	mineral N flux for decomp. of SOIL2	gN/m^2/s
SMINN_TO_SOIL1N_S2_vr	mineral N flux for decomp. of SOIL2	gN/m^3/s
SMINN_TO_SOIL1N_S3	mineral N flux for decomp. of SOIL3	gN/m^2/s
SMINN_TO_SOIL1N_S3_vr	mineral N flux for decomp. of SOIL3	gN/m^3/s
SMINN_TO_SOIL2N_L2	mineral N flux for decomp. of LITR2	gN/m^2/s
SMINN_TO_SOIL2N_L2_vr	mineral N flux for decomp. of LITR2	gN/m^3/s
SMINN_TO_SOIL2N_L3	mineral N flux for decomp. of LITR3	gN/m^2/s
SMINN_TO_SOIL2N_L3_vr	mineral N flux for decomp. of LITR3	gN/m^3/s
SMINN_TO_SOIL2N_S1	mineral N flux for decomp. of SOIL1	gN/m^2/s
SMINN_TO_SOIL2N_S1_vr	mineral N flux for decomp. of SOIL1	gN/m^3/s
SMINN_TO_SOIL3N_L3	mineral N flux for decomp. of LITR3	gN/m^2/s
SMINN_TO_SOIL3N_L3_vr	mineral N flux for decomp. of LITR3	gN/m^3/s
SMINN_TO_SOIL3N_S1	mineral N flux for decomp. of SOIL1	gN/m^2/s
SMINN_TO_SOIL3N_S1_vr	mineral N flux for decomp. of SOIL1	gN/m^3/s
SMINN_TO_SOIL3N_S2	mineral N flux for decomp. of SOIL2	gN/m^2/s
SMINN_TO_SOIL3N_S2_vr	mineral N flux for decomp. of SOIL2	gN/m^3/s
SMINN_TO_SOIL4N_S3	mineral N flux for decomp. of SOIL3	gN/m^2/s
SMINN_TO_SOIL4N_S3_vr	mineral N flux for decomp. of SOIL3	gN/m^3/s
SMIN_NH4	soil mineral NH4	gN/m^2
SMIN_NH4_TO_PLANT	plant uptake of NH4	gN/m^3/s
SMIN_NO3	soil mineral NO3	gN/m^2
SMIN_NO3_LEACHED	soil NO3 pool loss to leaching	gN/m^3/s
SMIN_NO3_MASSDENS	SMIN_NO3_MASSDENS	ugN/cm^3 soil
SMIN_NO3_RUNOFF	soil NO3 pool loss to runoff	gN/m^3/s
SMIN_NO3_TO_PLANT	plant uptake of NO3	gN/m^3/s
SMP	soil matric potential (vegetated landunits only)	mm
SNOAERFRC2L	surface forcing of all aerosols in snow, averaged only when snow is present (land)	W/m^2
SNOAERFRCL	surface forcing of all aerosols in snow (land)	W/m^2
SNOBCFRC2L	surface forcing of BC in snow, averaged only when snow is present (land)	W/m^2
SNOBCFRCL	surface forcing of BC in snow (land)	W/m^2
SNOBCMCL	mass of BC in snow column	kg/m2
SNOBCMSL	mass of BC in top snow layer	kg/m2
SNODSTFRC2L	surface forcing of dust in snow, averaged only when snow is present (land)	W/m^2
SNODSTFRCL	surface forcing of dust in snow (land)	W/m^2
SNODSTMCL	mass of dust in snow column	kg/m2
SNODSTMSL	mass of dust in top snow layer	kg/m2
SNOFSDSND	direct nir incident solar radiation on snow	W/m^2
SNOFSDSNI	diffuse nir incident solar radiation on snow	W/m^2
SNOFSDSVD	direct vis incident solar radiation on snow	W/m^2
SNOFSDSVI	diffuse vis incident solar radiation on snow	W/m^2
SNOFSRND	direct nir reflected solar radiation from snow	W/m^2
SNOFSRNI	diffuse nir reflected solar radiation from snow	W/m^2
SNOFSRVD	direct vis reflected solar radiation from snow	W/m^2
SNOFSRVI	diffuse vis reflected solar radiation from snow	W/m^2
SNOLIQFL	top snow layer liquid water fraction (land)	fraction
SNOOCFRC2L	surface forcing of OC in snow, averaged only when snow is present (land)	W/m^2
SNOOCFRCL	surface forcing of OC in snow (land)	W/m^2
SNOOCMCL	mass of OC in snow column	kg/m2
SNOOCMSL	mass of OC in top snow layer	kg/m2
SNORDSL	top snow layer effective grain radius	m^-6
SNOTTOPL	snow temperature (top layer)	K/m
SNOW	atmospheric snow	mm/s
SNOWDP	gridcell mean snow height	m
SNOWICE	snow ice	kg/m2
SNOWLIQ	snow liquid water	kg/m2
SNOW_DEPTH	snow height of snow covered area	m
SNOW_SINKS	snow sinks (liquid water)	mm/s
SNOW_SOURCES	snow sources (liquid water)	mm/s
SNOdTdzL	top snow layer temperature gradient (land)	K/m
SOIL1C	SOIL1 C	gC/m^2
SOIL1C_1m	SOIL1 C to 1 meter	gC/m^2
SOIL1C_30cm	SOIL1 C to 30 cm	gC/m^2
SOIL1C_TO_SOIL2C	decomp of soil 1 C to soil 2 C	gC/m^2/s
SOIL1C_TO_SOIL2C_vr	decomp of soil 1 C to soil 2 C	gC/m^3/s
SOIL1C_TO_SOIL3C	decomp of soil 1 C to soil 3 C	gC/m^2/s
SOIL1C_TO_SOIL3C_vr	decomp of soil 1 C to soil 3 C	gC/m^3/s
SOIL1C_activelayer	SOIL1 C in active layer	gC/m^2
SOIL1C_vr	SOIL1 C (vertically resolved)	gC/m^3
SOIL1N	SOIL1 C	gN/m^2
SOIL1N_1m	SOIL1 N to 1 meter	gN/m^2
SOIL1N_30cm	SOIL1 N to 30 cm	gN/m^2
SOIL1N_TO_SOIL2N	decomp of soil 1 N to soil 2 N	gN/m^2/s
SOIL1N_TO_SOIL2N_vr	decomp of soil 1 N to soil 2 N	gN/m^3/s
SOIL1N_TO_SOIL3N	decomp of soil 1 N to soil 3 N	gN/m^2/s
SOIL1N_TO_SOIL3N_vr	decomp of soil 1 N to soil 3 N	gN/m^3/s
SOIL1N_activelayer	SOIL1 N in active layer	gN/m^2
SOIL1N_vr	SOIL1 N (vertically resolved)	gN/m^3
SOIL1_HR_S2	Het. Resp. from soil 1	gC/m^2/s
SOIL1_HR_S2_vr	Het. Resp. from soil 1	gC/m^3/s
SOIL1_HR_S3	Het. Resp. from soil 1	gC/m^2/s
SOIL1_HR_S3_vr	Het. Resp. from soil 1	gC/m^3/s
SOIL2C	SOIL2 C	gC/m^2
SOIL2C_1m	SOIL2 C to 1 meter	gC/m^2
SOIL2C_30cm	SOIL2 C to 30 cm	gC/m^2
SOIL2C_TO_SOIL1C	decomp of soil 2 C to soil 1 C	gC/m^2/s
SOIL2C_TO_SOIL1C_vr	decomp of soil 2 C to soil 1 C	gC/m^3/s
SOIL2C_TO_SOIL3C	decomp of soil 2 C to soil 3 C	gC/m^2/s
SOIL2C_TO_SOIL3C_vr	decomp of soil 2 C to soil 3 C	gC/m^3/s
SOIL2C_activelayer	SOIL2 C in active layer	gC/m^2
SOIL2C_vr	SOIL2 C (vertically resolved)	gC/m^3
SOIL2N	SOIL2 C	gN/m^2
SOIL2N_1m	SOIL2 N to 1 meter	gN/m^2
SOIL2N_30cm	SOIL2 N to 30 cm	gN/m^2
SOIL2N_TO_SOIL1N	decomp of soil 2 N to soil 1 N	gN/m^2/s
SOIL2N_TO_SOIL1N_vr	decomp of soil 2 N to soil 1 N	gN/m^3/s
SOIL2N_TO_SOIL3N	decomp of soil 2 N to soil 3 N	gN/m^2/s
SOIL2N_TO_SOIL3N_vr	decomp of soil 2 N to soil 3 N	gN/m^3/s
SOIL2N_activelayer	SOIL2 N in active layer	gN/m^2
SOIL2N_vr	SOIL2 N (vertically resolved)	gN/m^3
SOIL2_HR_S1	Het. Resp. from soil 2	gC/m^2/s
SOIL2_HR_S1_vr	Het. Resp. from soil 2	gC/m^3/s
SOIL2_HR_S3	Het. Resp. from soil 2	gC/m^2/s
SOIL2_HR_S3_vr	Het. Resp. from soil 2	gC/m^3/s
SOIL3C	SOIL3 C	gC/m^2
SOIL3C_1m	SOIL3 C to 1 meter	gC/m^2
SOIL3C_30cm	SOIL3 C to 30 cm	gC/m^2
SOIL3C_TO_SOIL1C	decomp of soil 3 C to soil 1 C	gC/m^2/s
SOIL3C_TO_SOIL1C_vr	decomp of soil 3 C to soil 1 C	gC/m^3/s
SOIL3C_TO_SOIL4C	decomp of soil 3 C to soil 4 C	gC/m^2/s
SOIL3C_TO_SOIL4C_vr	decomp of soil 3 C to soil 4 C	gC/m^3/s
SOIL3C_activelayer	SOIL3 C in active layer	gC/m^2
SOIL3C_vr	SOIL3 C (vertically resolved)	gC/m^3
SOIL3N	SOIL3 C	gN/m^2
SOIL3N_1m	SOIL3 N to 1 meter	gN/m^2
SOIL3N_30cm	SOIL3 N to 30 cm	gN/m^2
SOIL3N_TO_SOIL1N	decomp of soil 3 N to soil 1 N	gN/m^2/s
SOIL3N_TO_SOIL1N_vr	decomp of soil 3 N to soil 1 N	gN/m^3/s
SOIL3N_TO_SOIL4N	decomp of soil 3 N to soil 4 N	gN/m^2/s
SOIL3N_TO_SOIL4N_vr	decomp of soil 3 N to soil 4 N	gN/m^3/s
SOIL3N_activelayer	SOIL3 N in active layer	gN/m^2
SOIL3N_vr	SOIL3 N (vertically resolved)	gN/m^3
SOIL3_HR_S1	Het. Resp. from soil 3	gC/m^2/s
SOIL3_HR_S1_vr	Het. Resp. from soil 3	gC/m^3/s
SOIL3_HR_S4	Het. Resp. from soil 3	gC/m^2/s
SOIL3_HR_S4_vr	Het. Resp. from soil 3	gC/m^3/s
SOIL4C	SOIL4 C	gC/m^2
SOIL4C_1m	SOIL4 C to 1 meter	gC/m^2
SOIL4C_30cm	SOIL4 C to 30 cm	gC/m^2
SOIL4C_activelayer	SOIL4 C in active layer	gC/m^2
SOIL4C_vr	SOIL4 C (vertically resolved)	gC/m^3
SOIL4N	SOIL4 C	gN/m^2
SOIL4N_1m	SOIL4 N to 1 meter	gN/m^2
SOIL4N_30cm	SOIL4 N to 30 cm	gN/m^2
SOIL4N_TO_SMINN	mineral N flux for decomp. of SOIL4	gN/m^2/s
SOIL4N_TO_SMINN_vr	mineral N flux for decomp. of SOIL4	gN/m^3/s
SOIL4N_activelayer	SOIL4 N in active layer	gN/m^2
SOIL4N_vr	SOIL4 N (vertically resolved)	gN/m^3
SOIL4_HR_atm	Het. Resp. from soil 4	gC/m^2/s
SOIL4_HR_atm_vr	Het. Resp. from soil 4	gC/m^3/s
SOILC	soil C	gC/m^2
SOILC_HR	soil C heterotrophic respiration	gC/m^2/s
SOILC_LOSS	soil C loss	gC/m^2/s
SOILICE	soil ice (vegetated landunits only)	kg/m2
SOILLIQ	soil liquid water (vegetated landunits only)	kg/m2
SOILPSI	soil water potential in each soil layer	MPa
SOILWATER_10CM	soil liquid water + ice in top 10cm of soil (veg landunits only)	kg/m2
SOMC_FIRE	C loss due to peat burning	gC/m^2/s
SOMFIRE	soil organic matter fire losses	gC/m^2/s
SOMHR	soil organic matter heterotrophic respiration	gC/m^2/s
SOM_ADV_COEF	advection term for vertical SOM translocation	m/s
SOM_C_LEACHED	total flux of C from SOM pools due to leaching	gC/m^2/s
SOM_DIFFUS_COEF	diffusion coefficient for vertical SOM translocation	m^2/s
SOM_N_LEACHED	total flux of N from SOM pools due to leaching	gN/m^2/s
SOYFIXN	soybean fixation	gN/m^2/s
SOYFIXN_TO_SMINN	Soybean fixation to soil mineral N	gN/m^2/s
SR	total soil respiration (HR + root resp)	gC/m^2/s
STEM_PROF	profile for litter C and N inputs from stems	1/m
STORAGE_GR	growth resp for growth sent to storage for later display	gC/m^2/s
STORVEGC	stored vegetation carbon, excluding cpool	gC/m^2
STORVEGN	stored vegetation nitrogen	gN/m^2
SUPPLEMENT_TO_SMINN	supplemental N supply	gN/m^2/s
SWdown	atmospheric incident solar radiation	W/m^2
SWup	upwelling shortwave radiation	W/m^2
SoilAlpha	factor limiting ground evap	unitless
SoilAlpha_U	urban factor limiting ground evap	unitless
T10	10-day running mean of 2-m temperature	K
TAUX	zonal surface stress	kg/m/s^2
TAUY	meridional surface stress	kg/m/s^2
TBOT	atmospheric air temperature	K
TBUILD	internal urban building temperature	K
TDA	daily average 2-m temperature	K
TEMPAVG_T2M	temporary average 2m air temperature	K
TEMPMAX_RETRANSN	temporary annual max of retranslocated N pool	gN/m^2
TEMPSUM_POTENTIAL_GPP	temporary annual sum of potential GPP	gC/m^2/yr
TG	ground temperature	K
TG_R	Rural ground temperature	K
TG_U	Urban ground temperature	K
TH2OSFC	surface water temperature	K
THBOT	atmospheric air potential temperature	K
TKE1	top lake level eddy thermal conductivity	W/(mK)
TLAI	total projected leaf area index	none
TLAKE	lake temperature	K
TOPO_FORC	topographic height sent to GLC	m
TOPT	topt coefficient for VOC calc	non
TOTCOLC	total column carbon, incl veg and cpool	gC/m^2
TOTCOLCH4	total belowground CH4, (0 for non-lake special landunits)	gC/m2
TOTCOLN	total column-level N	gN/m^2
TOTECOSYSC	total ecosystem carbon, incl veg but excl cpool	gC/m^2
TOTECOSYSN	total ecosystem N	gN/m^2
TOTFIRE	total ecosystem fire losses	gC/m^2/s
TOTLITC	total litter carbon	gC/m^2
TOTLITC_1m	total litter carbon to 1 meter depth	gC/m^2
TOTLITN	total litter N	gN/m^2
TOTLITN_1m	total litter N to 1 meter	gN/m^2
TOTPFTC	total pft-level carbon, including cpool	gC/m^2
TOTPFTN	total PFT-level nitrogen	gN/m^2
TOTPRODC	total wood product C	gC/m^2
TOTPRODN	total wood product N	gN/m^2
TOTSOMC	total soil organic matter carbon	gC/m^2
TOTSOMC_1m	total soil organic matter carbon to 1 meter depth	gC/m^2
TOTSOMN	total soil organic matter N	gN/m^2
TOTSOMN_1m	total soil organic matter N to 1 meter	gN/m^2
TOTVEGC	total vegetation carbon, excluding cpool	gC/m^2
TOTVEGN	total vegetation nitrogen	gN/m^2
TRAFFICFLUX	sensible heat flux from urban traffic	W/m^2
TRANSFER_DEADCROOT_GR	dead coarse root growth respiration from storage	gC/m^2/s
TRANSFER_DEADSTEM_GR	dead stem growth respiration from storage	gC/m^2/s
TRANSFER_FROOT_GR	fine root growth respiration from storage	gC/m^2/s
TRANSFER_GR	growth resp for transfer growth displayed in this timestep	gC/m^2/s
TRANSFER_LEAF_GR	leaf growth respiration from storage	gC/m^2/s
TRANSFER_LIVECROOT_GR	live coarse root growth respiration from storage	gC/m^2/s
TRANSFER_LIVESTEM_GR	live stem growth respiration from storage	gC/m^2/s
TREFMNAV	daily minimum of average 2-m temperature	K
TREFMNAV_R	Rural daily minimum of average 2-m temperature	K
TREFMNAV_U	Urban daily minimum of average 2-m temperature	K
TREFMXAV	daily maximum of average 2-m temperature	K
TREFMXAV_R	Rural daily maximum of average 2-m temperature	K
TREFMXAV_U	Urban daily maximum of average 2-m temperature	K
TSA	2m air temperature	K
TSAI	total projected stem area index	none
TSA_R	Rural 2m air temperature	K
TSA_U	Urban 2m air temperature	K
TSOI	soil temperature (vegetated landunits only)	K
TSOI_10CM	soil temperature in top 10cm of soil	K
TSOI_ICE	soil temperature (ice landunits only)	K
TSRF_FORC	surface temperature sent to GLC	K
TV	vegetation temperature	K
TV24	vegetation temperature (last 24hrs)	K
TV240	vegetation temperature (last 240hrs)	K
TWS	total water storage	mm
T_SCALAR	temperature inhibition of decomposition	unitless
Tair	atmospheric air temperature	K
U10	10-m wind	m/s
U10_DUST	10-m wind for dust model	m/s
ULRAD	upward longwave radiation above the canopy	W/m^2
URBAN_AC	urban air conditioning flux	W/m^2
URBAN_HEAT	urban heating flux	W/m^2
UST_LAKE	friction velocity (lakes only)	m/s
VA	atmospheric wind speed plus convective velocity	m/s
VEGFIRE	pft-level fire loss	gC/m^2/s
VOCFLXT	total VOC flux into atmosphere	moles/m2/sec
VOLR	river channel water storage	m3
WA	water in the unconfined aquifer (vegetated landunits only)	mm
WASTEHEAT	sensible heat flux from heating/cooling sources of urban waste heat	W/m^2
WF	soil water as frac. of whc for top 0.05 m	proportion
WFPS	WFPS	percent
WIND	atmospheric wind velocity magnitude	m/s
WOODC	wood C	gC/m^2
WOODC_ALLOC	wood C allocation	gC/m^2/s
WOODC_LOSS	wood C loss	gC/m^2/s
WOOD_HARVESTC	wood harvest carbon (to product pools)	gC/m^2/s
WOOD_HARVESTN	wood harvest N (to product pools)	gN/m^2/s
WTGQ	surface tracer conductance	m/s
W_SCALAR	Moisture (dryness) inhibition of decomposition	unitless
Wind	atmospheric wind velocity magnitude	m/s
XSMRPOOL	temporary photosynthate C pool	gC/m^2
XSMRPOOL_C13RATIO	C13/C(12+13) ratio for xsmrpool	proportion
XSMRPOOL_RECOVER	C flux assigned to recovery of negative xsmrpool	gC/m^2/s
Z0HG	roughness length over ground, sensible heat	m
Z0HV	roughness length over vegetation, sensible heat	m
Z0M	momentum roughness length	m
Z0MG	roughness length over ground, momentum	m
Z0MV	roughness length over vegetation, momentum	m
Z0QG	roughness length over ground, latent heat	m
Z0QV	roughness length over vegetation, latent heat	m
ZBOT	atmospheric reference height	m
ZII	convective boundary height	m
ZWT	water table depth (vegetated landunits only)	m
ZWT_CH4_UNSAT	depth of water table for methane production used in non-inundated area	m
ZWT_PERCH	perched water table depth (vegetated landunits only)	m
aais_area	Antarctic ice area	km^2
aais_mask	Antarctic mask	unitless
anaerobic_frac	anaerobic_frac	m3/m3
atmosphereC	atmosphere C	gC/m^2
atmosphereC_1m	atmosphere C to 1 meter	gC/m^2
atmosphereC_30cm	atmosphere C to 30 cm	gC/m^2
atmosphereC_activelayer	atmosphere C in active layer	gC/m^2
atmosphereC_vr	atmosphere C (vertically resolved)	gC/m^3
atmosphereN	atmosphere C	gN/m^2
atmosphereN_1m	atmosphere N to 1 meter	gN/m^2
atmosphereN_30cm	atmosphere N to 30 cm	gN/m^2
atmosphereN_activelayer	atmosphere N in active layer	gN/m^2
atmosphereN_vr	atmosphere N (vertically resolved)	gN/m^3
bsw	clapp and hornberger B	unitless
diffus	diffusivity	m^2/s
fr_WFPS	fr_WFPS	fraction
gris_area	Greenland ice area	km^2
gris_mask	Greenland mask	unitless
n2_n2o_ratio_denit	n2_n2o_ratio_denit	gN/gN
o2_decomp_depth_unsat	o2_decomp_depth_unsat	mol/m3/2
r_psi	r_psi	m
ratio_k1	ratio_k1	none
ratio_no3_co2	ratio_no3_co2	ratio
soil_bulkdensity	soil_bulkdensity	kg/m3
soil_co2_prod	soil_co2_prod	ug C / g soil / day
watfc	water field capacity	m^3/m^3
watsat	water saturated	m^3/m^3

---------------------------------------------
Examples of using different namelist features
---------------------------------------------

Below we will give examples of user namelists that activate different commonly used namelist features. We will discuss the namelist features in different examples and then show a user namelist that includes an example of the use of these features. First we will show the default namelist that doesn't activate any user options.

The default namelist
--------------------

Here we give the default namelist as it would be created for an "I1850CRUCLM45BGC" compset at 0.9x1.25 resolution with a gx1v6 land-mask on yellowstone. To edit the namelist you would edit the ``user_nl_clm`` user namelist with just the items you want to change. For simplicity we will just show the CLM namelist and NOT the entire file. In the sections below, for simplicity we will just show the user namelist (``user_nl_clm``) that will add (or modify existing) namelist items to the namelist.

Example 1-2. Default CLM Namelist
---------------------------------

```
&clm_inparm
 albice = 0.60,0.40
 co2_ppmv = 284.7
 co2_type = 'constant'
 create_crop_landunit = .false.
 dtime = 1800
 fatmlndfrc = '/glade/p/cesm/cseg/inputdata/share/domains/domain.lnd.fv0.9x1.25_gx1v6.090309.nc'
 finidat = 
'$DIN_LOC_ROOT/lnd/clm2/initdata_map/clmi.I1850CRUCLM45BGC.0241-01-01.0.9x1.25_g1v6_simyr1850_c130531.nc'
 fpftcon = '/glade/p/cesm/cseg/inputdata/lnd/clm2/pftdata/pft-physiology.c130503.nc'
 fsnowaging = '/glade/p/cesm/cseg/inputdata/lnd/clm2/snicardata/snicar_drdt_bst_fit_60_c070416.nc'
 fsnowoptics = '/glade/p/cesm/cseg/inputdata/lnd/clm2/snicardata/snicar_optics_5bnd_c090915.nc'
 fsurdat = '/glade/p/cesm/cseg/inputdata/lnd/clm2/surfdata_map/surfdata_0.9x1.25_simyr1850_c130415.nc'
 maxpatch_glcmec = 0
 more_vertlayers = .false.
 nsegspc = 20
 spinup_state = 0
 urban_hac = 'ON'
 urban_traffic = .false.
/
&ndepdyn_nml
 ndepmapalgo = 'bilinear'
 stream_fldfilename_ndep = 
'/glade/p/cesm/cseg/inputdata/lnd/clm2/ndepdata/fndep_clm_hist_simyr1849-2006_1.9x2.5_c100428.nc'
 stream_year_first_ndep = 1850
 stream_year_last_ndep = 1850
/
&popd_streams
 popdensmapalgo = 'bilinear'
 stream_fldfilename_popdens = 
'$DIN_LOC_ROOT/lnd/clm2/firedata/clmforc.Li_2012_hdm_0.5x0.5_AVHRR_simyr1850-2010_c130401.nc'
 stream_year_first_popdens = 1850
 stream_year_last_popdens = 1850
/
&light_streams
 lightngmapalgo = 'bilinear'
 stream_fldfilename_lightng = 
'/glade/p/cesm/cseg/inputdata/atm/datm7/NASA_LIS/clmforc.Li_2012_climo1995-2011.T62.lnfm_c130327.nc'
 stream_year_first_lightng = 0001
 stream_year_last_lightng = 0001
/
&clm_hydrology1_inparm
/
&clm_soilhydrology_inparm
/
&ch4par_in
 fin_use_fsat = .true.
/
```

Adding/removing fields on your primary history file
---------------------------------------------------

The primary history files are output monthly, and contain an extensive list of fieldnames, but the list of fieldnames can be added to using ``hist_fincl1`` or removed from by adding fieldnames to ``hist_fexcl1``. A sample user namelist ``user_nl_clm`` adding few new fields (cosine of solar zenith angle, and solar declination) and excluding a few standard fields is (ground temperature, vegetation temperature, soil temperature and soil water).:

Example 1-3. Example user_nl_clm namelist adding and removing fields on primary history file
--------------------------------------------------------------------------------------------

``
 hist_fincl1 = 'COSZEN', 'DECL'
 hist_fexcl1 = 'TG', 'TV', 'TSOI', 'H2OSOI'
``

Adding auxiliary history files and changing output frequency
------------------------------------------------------------

The ``hist_fincl2`` through ``hist_fincl6`` set of namelist variables add given history fieldnames to auxiliary history file "streams", and ``hist_fexcl2`` through ``hist_fexcl6`` set of namelist variables remove given history fieldnames from history file auxiliary "streams". A history "stream" is a set of history files that are produced at a given frequency. By default there is only one stream of monthly data files. To add more streams you add history fieldnames to ``hist_fincl2`` through ``hist_fincl6``. The output frequency and the way averaging is done can be different for each history file stream. By default the primary history files are monthly and any others are daily. You can have up to six active history streams, but you need to activate them in order. So if you activate stream "6" by setting ``hist_fincl6``, but if any of ``hist_fincl2`` through ``hist_fincl5`` are unset, only the history streams up to the first blank one will be activated.

The frequency of the history file streams is given by the namelist variable ``hist_nhtfrq`` which is an array of rank six for each history stream. The values of the array ``hist_nhtfrq`` must be integers, where the following values have the given meaning:

*Positive value* means the output frequency is the number of model steps between output.
*Negative value* means the output frequency is the absolute value in hours given (i.e -1 would mean an hour and -24 would mean a full day). Daily (-24) is the default value for all auxiliary files.
*Zero* means the output frequency is monthly. This is the default for the primary history files.

The number of samples on each history file stream is given by the namelist variable ``hist_mfilt`` which is an array of rank six for each history stream. The values of the array ``hist_mfilt`` must be positive integers. By default the primary history file stream has one time sample on it (i.e. output is to separate monthly files), and all other streams have thirty time samples on them.

A sample user namelist ``user_nl_clm`` turning on four extra file streams for output: daily, six-hourly, hourly, and every time-step, leaving the primary history files as monthly, and changing the number of samples on the streams to: yearly (12), thirty, weekly (28), daily (24), and daily (48) is:

Example 1-4. Example user_nl_clm namelist adding auxiliary history files and changing output frequency
------------------------------------------------------------------------------------------------------

```
 hist_fincl2 = 'TG', 'TV'
 hist_fincl3 = 'TG', 'TV'
 hist_fincl4 = 'TG', 'TV'
 hist_fincl5 = 'TG', 'TV'
 hist_nhtfrq = 0, -24, -6, -1, 1
 hist_mfilt  = 12, 30, 28, 24, 48
```

Removing all history fields
---------------------------

Sometimes for various reasons you want to remove all the history fields either because you want to do testing without any output, or you only want a very small custom list of output fields rather than the default extensive list of fields. By default only the primary history files are active, so technically using ``hist_fexcl1`` explained in the first example, you could list ALL of the history fields that are output in ``hist_fexcl1`` and then you wouldn't get any output. However, as the list is very extensive this would be a cumbersome thing to do. So to facilitate this ``hist_empty_htapes`` allows you to turn off all default output. You can still use ``hist_fincl1`` to turn your own list of fields on, but you then start from a clean slate. A sample user namelist ``user_nl_clm`` turning off all history fields and then activating just a few selected fields (ground and vegetation temperatures and absorbed solar radiation) is:

Example 1-5. Example user_nl_clm namelist removing all history fields
---------------------------------------------------------------------

```
 hist_empty_htapes = .true.
 hist_fincl1 = 'TG', 'TV', 'FSA'
```

Note, you could also build adding the "-noio" option to ``CLM_CONFIG_OPTS``. But, this would build the model without history output and you wouldn't be able to add that in later.

Various ways to change history output averaging flags
-----------------------------------------------------

There are two ways to change the averaging of output history fields. The first is using ``hist_avgflag_pertape`` which gives a default value for each history stream, the second is when you add fields using ``hist_fincl*``, you add an averaging flag to the end of the field name after a colon (for example 'TSOI:X', would output the maximum of TSOI). The types of averaging that can be done are:

*A* Average, over the output interval.
*I* Instantaneous, output the value at the output interval.
*X* Maximum, over the output interval.
*M* Minimum, over the output interval.

The default averaging depends on the specific fields, but for most fields is an average. A sample user namelist ``user_nl_clm`` making the monthly output fields all averages (except TSOI for the first two streams and FIRE for the 5th stream), and adding auxiliary file streams for instantaneous (6-hourly), maximum (daily), minimum (daily), and average (daily). For some of the fields we diverge from the per-tape value given and customize to some different type of optimization.

Example 1-6. Example user_nl_clm namelist with various ways to average history fields
-------------------------------------------------------------------------------------

```
 hist_empty_htapes = .true.
 hist_fincl1 = 'TSOI:X', 'TG',   'TV',   'FIRE',   'FSR', 'FSH', 
               'EFLX_LH_TOT', 'WT'
 hist_fincl2 = 'TSOI:X', 'TG',   'TV',   'FIRE',   'FSR', 'FSH', 
               'EFLX_LH_TOT', 'WT'
 hist_fincl3 = 'TSOI',   'TG:I', 'TV',   'FIRE',   'FSR', 'FSH', 
               'EFLX_LH_TOT', 'WT'
 hist_fincl4 = 'TSOI',   'TG',   'TV:I', 'FIRE',   'FSR', 'FSH', 
               'EFLX_LH_TOT', 'WT'
 hist_fincl5 = 'TSOI',   'TG',   'TV',   'FIRE:I', 'FSR', 'FSH', 
               'EFLX_LH_TOT', 'WT'
 hist_avgflag_pertape = 'A', 'I', 'X',   'M', 'A'
 hist_nhtfrq = 0, -6, -24, -24, -24
```

In the example we put the same list of fields on each of the tapes: soil-temperature, ground temperature, vegetation temperature, emitted longwave radiation, reflected solar radiation, sensible heat, total latent-heat, and total water storage. We also modify the soil-temperature for the primary and secondary auxiliary tapes by outputting them for a maximum instead of the prescribed per-tape of average and instantaneous respectively. For the tertiary auxiliary tape we output ground temperature instantaneous instead of as a maximum, and for the fourth auxiliary tape we output vegetation temperature instantaneous instead of as a minimum. Finally, for the fifth auxiliary tapes we output ``FIRE`` instantaneously instead of as an average.

**Note:** We also use ``hist_empty_htapes`` as in the previous example, so we can list ONLY the fields that we want on the primary history tapes.

Outputting history files as a vector in order to analyze the plant function types within gridcells
--------------------------------------------------------------------------------------------------

By default the output to history files are the grid-cell average of all land-units, and vegetation types within that grid-cell, and output is on the full 2D latitude/longitude grid with ocean masked out. Sometimes it's important to understand how different land-units or vegetation types are acting within a grid-cell. The way to do this is to output history files as a 1D-vector of all land-units and vegetation types. In order to display this, you'll need to do extensive post-processing to make sense of the output. Often you may only be interested in a few points, so once you figure out the 1D indices for the grid-cells of interest, you can easily view that data. 1D vector output can also be useful for single point datasets, since it's then obvious that all data is for the same grid cell.

To do this you use ``hist_dov2xy`` which is an array of rank six for each history stream. Set it to ``.false.`` if you want one of the history streams to be a 1D vector. You can also use ``hist_type1d_pertape`` if you want to average over all the: Plant-Function-Types, columns, land-units, or grid-cells. A sample user namelist ``user_nl_clm`` leaving the primary monthly files as 2D, and then doing grid-cell (GRID), column (COLS), and no averaging over auxiliary tapes output daily for a single field (ground temperature) is:

Example 1-7. Example user_nl_clm namelist outputting some files in 1D Vector format
-----------------------------------------------------------------------------------

```
 hist_fincl2 = 'TG'
 hist_fincl3 = 'TG'
 hist_fincl4 = 'TG'
 hist_fincl5 = 'TG'
 hist_fincl6 = 'TG'
 hist_dov2xy = .true., .false., .false., .false.
 hist_type2d_pertape = ' ', 'GRID', 'COLS', ' '
 hist_nhtfrq = 0, -24, -24, -24

```

.. warning:: LAND and COLS are also options to the pertape averaging, but currently there is a bug with them and they fail to work.

**Note:** Technically the default for hist_nhtfrq is for primary files output monthly and the other auxiliary tapes for daily, so we don't actually have to include hist_nhtfrq, we could use the default for it. Here we specify it for clarity.

.. caution:: LAND and COLS are also options to the pertape averaging, but currently there is a bug with them and they fail to work. 

Visualizing global 1D vector files will take effort. You'll probably want to do some post-processing and possibly just extract out single points of interest to see what is going on. Since, the output is a 1D vector, of only land-points traditional plots won't be helpful. The number of points per grid-cell will also vary for anything, but grid-cell averaging. You'll need to use the output fields pfts1d_ixy, and pfts1d_jxy, to get the mapping of the fields to the global 2D array. pfts1d_itype_veg gives you the PFT number for each PFT. Most likely you'll want to do this analysis in a data processing tool (such as NCL, Matlab, Mathmatica, IDL, etcetera that is able to read and process NetCDF data files).

Conclusion to namelist examples
-------------------------------

We've given various examples of namelists that feature the use of different namelist options to customize a case for particular uses. Most the examples revolve around how to customize the output history fields. This should give you a good basis for setting up your own CLM namelist.