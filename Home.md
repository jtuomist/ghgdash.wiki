The purpose of ghgdash package (greenhouse gas emission dashboard) is to estimate and predict indicator values of a climate action plan. The package was developed for the city of Helsinki, but it is intentionally made generic so that it can be used by any municipality.

# Contents of the package

This wiki site documents the package content and gives guidance for its use. 

A key file in the root directory is variables.py. It defines the overall variables of the model, such as municipality name, start and end years, emission targets etc.

The package contains the following folders.

## [Attic](../tree/master/Attic)

Attic contains...

## [calc](../tree/master/calc)

calc contains the actual modules for greenhouse gas emissions and other impacts. These are described in more detail in [Contents of greenhouse gas dashboard](./Contents-of-greenhouse-gas-dashboard).

## [common](../tree/master/common)

common contains generic information for the dashboard. For example, file [settings.py](../blob/common/settings.py) contains the technical model information.

## [components](../tree/master/components)

components defines the component types used. These include cards (where a single variable is shown as a time series graph), card connectors (?), pages of the model, navigation bar, graphs (within cards), and stickybar (a summary bar of emission reductions; also known as pötkylä)

## [pages](../tree/master/pages)

pages defines the content and layout of each page in the model.

## [styles](../tree/master/styles)

styles defines the styles and colours used on the pages.

## [utils](../tree/master/utils)

utils contains e.g. colours for different emission sectors and instructions about where and how to load data.
