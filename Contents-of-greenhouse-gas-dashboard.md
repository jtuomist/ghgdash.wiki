Welcome to the ghgdash wiki!

This repository contains materials and code to build a dashboard of greenhouse gas emissions and scenarios for organizations that have climate action plans. Originally this was developed for the city of Helsinki and their Carbon Neutral Helsinki 2035 Action Plan.

We have designed the repository to contain [knowledge crystals](http://en.opasnet.org/w/Knowledge_crystal), i.e. web pages that have a specific research question that is collaboratively answered based on rationale containing data, discussion, and critique.

The package contains modules for the functionalities listed below. Each page answers a specific question about a particular location and time range. The original dashboard was developed for Helsinki in 2019..2035. In the questions, X should be replaced by the location and time of that particular case.
## [__init__.py](../blob/master/calc/__init__.py)
Question: What are the ...? needed in ghgdash calculations?

## [bass.py](../blob/master/calc/bass.py)
Question: How to calculate the infusion of a new technology into a market using the Bass model in X?

## [buildings.py](../blob/master/calc/buildings.py)
Question: How to calculate the size of a building stock (in floor area) along time in X?

## [cars.py](../blob/master/calc/cars.py)
Question: How to calculate the composition and mileage of a car fleet in X?

## [cars_health.py NOTE a different branch](../blob/jtuomist-patch-health/calc/cars_health.py)
Question: How to calculate the health impacts of car use in X?

### Answer

The health effects of PM2.5 emissions from cars are calculated by

burder_of_disease = mileage * emission_factor * unit_health_cost / VOLY

where
* Mileage driven by cars (mileage) (from [predict_cars_mileage from cars.py](../blob/master/calc/cars.py)
* Unit health cost of fine particle (PM2.5) emission from cars (unit_health_cost). We use the median value from [IHKU project](https://www.syke.fi/hankkeet/ihku/ihkumalli), namely 140 €/kg for urban areas and 13 €/kg for rural areas.
* Value per life year (VOLY). We use mean value from [IHKU project](https://www.syke.fi/hankkeet/ihku/ihkumalli), namely 160000 €/life-year.
* Emission factors for PM2.5 of different types of cars from Lipasto (emission_factor). The values assume 27 % of city and 73 % of road driving. [Diesel cars](http://lipasto.vtt.fi/yksikkopaastot/henkiloliikenne/tieliikenne/henkiloautot/hadies.htm) 0.023 g/km, [gasoline cars](http://lipasto.vtt.fi/yksikkopaastot/henkiloliikenne/tieliikenne/henkiloautot/habens.htm) 0.0026 g/km, and [electric cars](http://lipasto.vtt.fi/yksikkopaastot/henkiloliikenne/tieliikenne/henkiloautot/hasahko.htm) 0.69 MJ/km of energy or 0.19 kWh/km of electric energy (assuming practically no energy loss). At this stage, we can ignore the health impacts of electric cars, because a) the electricity is produced in power plants with way smaller emission factors for PM2.5 than those of cars, and b) the emissions occur from high stacks making the intake fractions way smaller than those of cars.
* Accident rates and impacts of active transport (exercise and health benefits) are assumed to be the same for all car types and therefore ignored here.

## [district_heating.py](../blob/master/calc/district_heating.py)
Question: How to calculate the production of district heating and related power in case of combined heat and power (CHP) in X?

## [district_heating_consumption.py](../blob/master/calc/district_heating_consumption.py)
Question: How to calculate the district heat consumption of a building stock in X?

## [electricity.py](../blob/master/calc/electricity.py)
Question: How to calculate the consumption of electricity in X?

## [emissions.py](../blob/master/calc/emissions.py)
Question: How to calculate the emission reductions based on the user-defined values of a scenario in X?

## [geothermal.py](../blob/master/calc/geothermal.py)
Question: How to calculate the heat production of geothermal heating in X?

## [population.py](../blob/master/calc/population.py)
Question: How to calculate the population size in X?

## [solar_power.py](../blob/master/calc/solar_power.py)
Question: How to calculate the power production of solar panels in X?

## [utils.py](../blob/master/calc/utils.py)
Question: What generic functions are needed to produce a whole scenario tool in X?
