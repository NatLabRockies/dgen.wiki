## High-Level Overview:
The input sheet is the primary way the model is configured. It maps the selected drop down options to various tables in the codebase as well as the database that are used in the model run. Additional inputs that are relatively sensitive to change are also included in the input sheet. These include the Solar Bass Diffusion Parameters, ITC rate incentives, and Net Metering. These are all described in more detail below. This input worksheet description has been contributed by user @yifang-zhu-pge

####  Scenario Name: 
User Defined input
#### Technology: 
Solar + Storage or Solar
#### Agent File: 
The user defined file must be the same name of the agent file you want to run without the file extension (i.e. '.pkl').
#### Region to Analyze: 
Drop down options are either "United States" or the name of an individual state.
#### Markets: 
Only Residential, Only Commercial or Residential + Commercial
#### Load Growth Scenario: 
Several options are available and link to tables within the "difusion_shared" schema in the database (Diffusion_shared.aeo_load_growth_projections). Available options come from the 2019 Annual Energy Outlook. There is also a "User Defined" option available if the user wants to use their own load growth data/assumptions. This must be formatted in the same way as the AEO scenarios.
####  Retail Electricity Price Escalation Scenario: 
Several options are available and link to tables within the "difusion_shared" schema in the database. Available options come from the 2019 Annual Energy Outlook. There is also a "User Defined" option available (`elec_prices`) if the user wants to use their own load growth data/assumptions. This must be formatted in the same way as the AEO scenarios.
CSV file required columns (4,958 rows): 
* ba: balancing area
* year
* elec_price_res (anticipated/observed average cost of retail electricity for the balancing area)
* elec_price_com,
* elec_price_ind

#### Wholesale Electricity Price Scenario: 
CSV file required columns (134 rows): 
* ba
* all model years: 2014 through 2050
#### PV Price Scenario: 
Drop down options come from the Annual Technology Baseline 2019 Report. A User Defined field is also available ('pv_prices'). This must be formatted in the same way as the ATB scenarios.
CSV file required columns (37 rows):
* year
* system_capex_per_kw_res: residential system capital expenditure per kw
* system_capex_per_kw_com: commercial system capital expenditure per kw
* system_capex_per_kw_ind: industrial system capital expenditure per kw
* system_om_per_kw_res: residential System Operations and Maintenance (O&M) costs per kw
* system_om_per_kw_com: commercial System Operations and Maintenance (O&M) costs per kw
* system_om_per_kw_ind: industrial System Operations and Maintenance (O&M) costs per kw
* system_variable_om_per_kw_res: residential variable Operations and Maintenance (O&M) costs per kilowatt (kW)
* system_variable_om_per_kw_com: commercial variable Operations and Maintenance (O&M) costs per kilowatt (kW)
* system_variable_om_per_kw_ind: industrial variable Operations and Maintenance (O&M) costs per kilowatt (kW)

#### PV Technical Performance Scenario: 
CSV file required columns (37 rows): 
* year
* pv_kw_per_sqft_res: residential PV power density (in kilowatts per square foot)
* pv_kw_per_sqft_com: commercial PV power density (in kilowatts per square foot)
* pv_kw_per_sqft_ind: industrial PV power density (in kilowatts per square foot)
* pv_degradation_factor_res: the rate at which the performance of residential PV panels decreases over time, expressed as a percentage per year
* pv_degradation_factor_com: the rate at which the performance of commercial PV panels decreases over time, expressed as a percentage per year
* pv_degradation_factor_ind: the rate at which the performance of industrial PV panels decreases over time, expressed as a percentage per year

####  Storage Cost Scenario: 
CSV file required columns (37 rows): 
* year
* batt_capex_per_kwh_res: the capital expenditure (CAPEX) for residential batteries, expressed in terms of cost per kilowatt-hour (kWh) of battery capacity
* batt_capex_per_kw_res: the capital expenditure (CAPEX) for residential batteries, expressed in terms of cost per kilowatt (kW) of battery
* batt_capex_per_kwh_nonres: the capital expenditure (CAPEX) for non-residential batteries, expressed in terms of cost per kilowatt-hour (kWh) of battery
* batt_capex_per_kw_nonres: the capital expenditure (CAPEX) for non-residential batteries, expressed in terms of cost per kilowatt (kW) of battery
* linear_constant_res: a base value for the cost of a residential battery system used in financial models within financial_functions.py
* linear_constant_nonres: a base value for the cost of a non-residential battery system used in financial models within financial_functions.py
* batt_om_per_kw_res: the operation and maintenance (O&M) cost per kilowatt (kW) of residential battery capacity
* batt_om_per_kwh_res: the operation and maintenance (O&M) cost per kilowatt-hour (kWh) of residential battery capacity
* batt_om_per_kw_nonres: the operation and maintenance (O&M) cost per kilowatt (kW) of non-residential battery capacity
* batt_om_per_kwh_nonres: the operation and maintenance (O&M) cost per kilowatt-hour (kWh) of non-residential battery capacity
* batt_replace_frac_kw: representative of battery degradation over time but not used by the model
* batt_replace_frac_kwh: representative of battery degradation over time but not used by the model

#### Storage Technical Performance Scenario (`batt_tech_performance`):
CSV file required columns (62 rows): 
* year
* batt_eff_res: the efficiency of a residential battery system, expressed as a percentage of energy retained after storage and discharge
* batt_eff_com: the efficiency of a commercial battery system, expressed as a percentage of energy retained after storage and discharge
* batt_eff_ind: the efficiency of a industrial battery system, expressed as a percentage of energy retained after storage and discharge
* batt_lifetime_yrs_res: the expected lifetime of a residential battery system, measured in years
* batt_lifetime_yrs_com: the expected lifetime of a commercial battery system, measured in years
* batt_lifetime_yrs_ind: the expected lifetime of an industrial battery system, measured in years

#### PV + Storage Cost Scenario (`pv_plus_batt_prices`): 
CSV file required columns (37 rows): 
* year
* tech: indicate the technology
* system_capex_per_kw_res: residential system capital expenditure per kw
* system_capex_per_kw_nonres: non-residential system capital expenditure per kw
* batt_capex_per_kwh_res: the capital expenditure (CAPEX) for residential batteries, expressed in terms of cost per kilowatt-hour (kWh) of battery capacity
* batt_capex_per_kw_res: the capital expenditure (CAPEX) for residential batteries, expressed in terms of cost per kilowatt (kW) of battery
* batt_capex_per_kwh_nonres: the capital expenditure (CAPEX) for non-residential batteries, expressed in terms of cost per kilowatt-hour (kWh) of battery
* batt_capex_per_kw_nonres: the capital expenditure (CAPEX) for non-residential batteries, expressed in terms of cost per kilowatt (kW) of battery
* linear_constant_res: a base value for the cost of a residential battery system used in financial models within financial_functions.py
* linear_constant_nonres: a base value for the cost of a non-residential battery system used in financial models within financial_functions.py
* batt_om_per_kw_res: the operation and maintenance (O&M) cost per kilowatt (kW) of residential battery capacity
* batt_om_per_kwh_res: the operation and maintenance (O&M) cost per kilowatt-hour (kWh) of residential battery capacity
* batt_om_per_kw_nonres: the operation and maintenance (O&M) cost per kilowatt (kW) of non-residential battery capacity
* batt_om_per_kwh_nonres: the operation and maintenance (O&M) cost per kilowatt-hour (kWh) of non-residential battery capacity
* batt_replace_frac_kw: representative of battery degradation over time but not used by the model
* batt_replace_frac_kwh: representative of battery degradation over time but not used by the model

####  Financing Scenario (`financing_terms`): 
The user can specify the file name (without an extension) of a financing scenario corresponding to those listed in the "diffusion_shared" schema of the database.
CSV file required columns (19 rows): 
* year
* economic_lifetime_yrs: the economic lifetime of the system, measured in years. It represents the number of years over which the system is expected to remain economically viable and provide value. After this period, the system might be considered outdated, inefficient, or no longer cost-effective, even if it still operates.
* loan_term_yrs_res: the length of the loan term used to finance the system in residential scenario, measured in years. It defines how long the financing agreement lasts before it must be fully paid off.
* loan_interest_rate_res: the loan interest rate in residential scenario
* down_payment_fraction_res: the down payment fraction in residential scenario.
* real_discount_rate_res: the residential rate at which future cash flows are discounted to account for the time value of money, excluding inflation. It is expressed as a percentage.
* tax_rate_res: the tax rate that applies to the financial transactions or income generated by the system in residential scenario. It’s expressed as a percentage and is used to calculate the amount of taxes owed on income or savings generated by the system.
* loan_term_yrs_nonres: the length of the loan term used to finance the system in non-residential scenario, measured in years. It defines how long the financing agreement lasts before it must be fully paid off.
* loan_interest_rate_nonres: the loan interest rate in non-residential scenario.
* down_payment_fraction_nonres: the down payment fraction in non-residential scenario.
* real_discount_rate_nonres: the non-residential rate at which future cash flows are discounted to account for the time value of money, excluding inflation. It is expressed as a percentage.
* tax_rate_nonres: the tax rate that applies to the financial transactions or income generated by the system in non-residential scenario. It’s expressed as a percentage and is used to calculate the amount of taxes owed on income or savings generated by the system.

#### Depreciation Scenario (`depreciation_schedules`): 
The user can specify the file name (without an extension) of a depreciation schedule corresponding to those listed in the "diffusion_shared" schema of the database. The depreciation schedule is typically a series of fractions or percentages that apply to the asset's value over time. For example, the first year might have a depreciation of 10%, the second year 15%, and so on.
CSV file required columns (37 rows): 
* year
* sector_abbr
* 1 thorough 6 representing the depreciation schedule for 6 years.

#### Value of Resiliency Scenario (`value_of_resiliency`):
CSV file required columns (147 rows): 
* state_abbr
* saidi: System Average Interruption Duration Index. A reliability metric used to quantify the average duration of power outages. It is measured in hours and reflects how long, on average, customers are without power in a given year.
* saifi: System Average Interruption Frequency Index. A metric that measures the average number of interruptions experienced by a customer in a given year. It's a measure of outage frequency.
* sector_abbr: text.
* interruption_cost_per_event_usd: The cost of an interruption event, expressed in USD (U.S. Dollars)
* interruption_cost_per_average_kw_usd: The cost per average kW of power loss, measured in USD.
* interruption_cost_per_unserved_kwh_usd: The cost of unserved energy in USD per kilowatt-hour (kWh).
* value_of_resiliency_usd: The estimated economic value, in U.S. dollars, of improved resiliency in an energy system or infrastructure, typically reflecting the cost savings or benefits associated with reducing downtime, preventing disruptions, or mitigating the impact of power outages or other disruptions.

#### Carbon Intensity Scenario (`carbon_intensities`):
CSV file required columns (931 rows): 
* state_abbr
* grid_carbon_intensity_tco2_per_kwh by year (2014 through 2050 every 2 years): represents the carbon intensity of electricity generated by the grid, measured in tons of carbon dioxide (tCO₂) per kilowatt-hour (kWh). This metric indicates the amount of carbon dioxide emissions produced for each unit of electricity consumed.

#### Description of bass parameters:
The dGen model is calibrated by fitting two parameters of the Bass Diffusion model, p and q. These parameters correspond respectively to the probability of an “innovator” and an “imitator” adopting in a given year. The market share parameter (M) is exogenously stated based on customer willingness-to-pay surveys. The time period variable (t) is not calibrated but solved for as the number of years implied by the Bass model since adoption began. For shorthand this variable is referred to as the time-equivalent, or teq. Future calibration efforts could explore alternate ways to calibrate teq to improve goodness-of-fit.

Calibration of the model was performed at the state-sector level by fitting a backcasted version of the model from 2014 – 2018. A reduced form version of the dGen model is recursively run over different parameter combinations. The grid search is performed using a genetic algorithm that evolves to minimize the difference between the modeled and empirical adoption for a given state-sector.

Based on a literature review of the adoption of comparable consumer technologies, constraints are placed on the p and q parameter bounds of p ϵ [0.0001, 0.002] and q ϵ [0.2, 0.4]. These result in a minimum time to peak adoption of 13.2 years and a maximum of 38.0 years. Without these constraints, the estimated parameters resulted in unrealistic diffusion timescales.

When calculating the backcasted model the market saturation parameter (M) is not uniquely calculated for each backcasted year. Instead the M value for 2018 is used for all of the backcasted periods. In theory using unique M-values for each historic year should yield an improved model fit because it better reflects changing economic conditions. However, in practice the time period-varying M values lead to worse fit, presumably because the M-values are misestimated. Due to concerns of statistical degrees of freedom in the number of backcasted years available, a validation exercise was not conducted but is planned for future work. A table of the calibrated parameters is given below and is also in the input sheet.

Input worksheet description contributed by user @yifang-zhu-pge