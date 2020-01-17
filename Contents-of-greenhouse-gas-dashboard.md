Welcome to the ghgdash wiki!

This repository contains materials and code to build a dashboard of greenhouse gas emissions and scenarios for organizations that have climate action plans. Originally this was developed for the city of Helsinki and their Carbon Neutral Helsinki 2035 Action Plan.

We have designed the repository to contain [knowledge crystals](http://en.opasnet.org/w/Knowledge_crystal), i.e. web pages that have a specific research question that is collaboratively answered based on rationale containing data, discussion, and critique.

The package contains modules for the functionalities listed below. Each page answers a specific question about a particular location and time range. The original dashboard was developed for Helsinki in 2019..2035. In the questions, X should be replaced by the location and time of that particular case.
* __init__.py: What are the ...

## [pass.by](../tree/master/calc/pass.by)
Question: How to calculate the infusion of a new technology into a market using the Bass model in X?

* buildings.py: How to calculate the size of a building stock (in floor area) along time in X?
* cars.py: How to calculate the composition and mileage of a car fleet in X?
* district_heating.py: How to calculate the production of district heating and related power in case of combined heat and power (CHP) in X?
* district_heating_consumption.py: How to calculate the district heat consumption of a building stock in X?
* electricity.py: How to calculate the consumption of electricity in X?
* emissions.py: How to calculate the emission reductions based on the user-defined values of a scenario in X?
* geothermal.py: How to calculate the heat production of geothermal heating in X?
* population.py: How to calculate the population size in X?
* solar_power.py_ How to calculate the power production of solar panels in X?
* utils.py: What generic functions are needed to produce a whole scenario tool in X?
