This module utilises the code from [Opasnet](http://en.opasnet.org/w/Health_impact_assessment) and it is briefly described here.

![Insight network of health impact assessment](http://en.opasnet.org/en-opwiki/images/a/ac/Health_impact_assessment_model.svg)

## HIA code from Opasnet

The functions below are those of the respective ovariables in the Opasnet Health Impact Assessment (HIA) model. If the function just return zero, this implies that the result of that ovariable must come from data rather than modelling from upstream ovariables.

These codes were extracted from Opasnet using this code:

`library(OpasnetUtils)`  
`objects.latest("Op_en6177", code_name="waterguide")`  

`gr <- scrape(type="assessment")`  
`objects.latest("Op_en3861", "makeGraph") # [[Insight network]]`  
`gr <- makeGraph(gr)`  
`render_graph(gr)`  

`ovas <- c("exposure","BW","dose","ERF_micr","ERF","RR","frexposed",`  
`          "P_illness","PAF","population","case_burden","BoD","BoDattr")`  

`fo <- character()`  
`for(i in ovas) {`  
`  fo <- c(fo, get(i)@name, deparse(get(i)@formula))`  
`}`  
`write(fo,"tst.txt")`  

Exposure to a pollutant is typically a product of concentration of pollutant in a medium (food, water, air) and amount (or rate) ingested or breathed. Typically indexed by population subgroups.

`exposure`  
`function (...) `  
`{`  
    `out <- TreatedConcentration * RawConsumption`  
    `colnames(out@output)[colnames(out@output) == "Pathogen"] <- "Exposure_agent"`  
    `return(out)`  
`}`  

Body weight is typically data indexed by population subgroup.

`BW`  
`function (...) `  
`{`  
    `0`  
`}`  

Dose differs from exposure in such a way that for exposure-response functions (ERF), there may be a need to use logarithmic or body weight scaling. The scaling is done here.

`dose`  
`function (...) `  
`{`  
    `out <- exposure`  
    `outbw <- out/BW`  
    `outbw$Scaling <- "BW"`  
    `outlog <- log10(out)`  
    `outlog$Scaling <- "Log10"`  
    `out$Scaling <- "None"`  
    `out <- OpasnetUtils::combine(out, outbw, outlog)`  
    `return(out)`  
`}`  

`ERF_micr`  
`function (...) `  
`{`  
    `0`  
`}`  

Exposure-response function (ERF) is an ovariable that typically comes from data. For a large model, ERF may be a combination of ERFs loaded from different pages at Opasnet.

`ERF`  
`function (...) `  
`return(ERF_micr)`  

Relative risk (RR) is the risk of an exposed individual compared with a counterfactual unexposed individual using the modelled exposures. (The relative risk that is caused by 1 unit exposure difference is marked with RR⁰ in this notation.) This function is complex, because the ERF functions to calculate RR may vary from one exposure agent to another.

In ERF, there are two parameters (ERF and threshold) combined into a single ovariable. The housekeeping function "clean" takes one of them for further use. The possible ER functions are the following.
1. The risk increases proportionally when the dose increases by one unit (but only when above a threshold).
2. The risk is proportional to function 1 + (dose * Imax)/(dose + ed50), where Imax is the maximum risk and ed50 the dose that gives 50 % change from the background risk.

`RR`  
`function (...) `  
`{`  
    `t1 <- t2 <- Ovariable()`  
    `clean <- function(ova, obs) {`  
        `parameter <- c("ERF", "Threshold")`  
        `ova <- ova[ova$Observation == parameter[obs], colnames(ova@output) != `  
            `"Observation"]`  
        `colnames(ova@output)[colnames(ova@output) == paste0(ova@name, `  
            `"Result")] <- "Result"`  
        `ova@name <- character()`  
        `return(ova)`  
    `}`  
    `tmp <- ERF[ERF$ER_function %in% c("RR", "OR"), ]`  
    `if (nrow(tmp@output) > 0) {`  
        `rr <- clean(tmp, 1)`  
        `threshold <- clean(tmp, 2)`  
        `if ("OR" %in% tmp$ER_function) `  
            `warning("OR is simply assumed to equal RR, which is fair approximation with small OR and low incidence.\n")`  
        `dose2 <- dose - threshold`  
        `result(dose2) <- pmax(0, result(dose2))`  
        `t1 <- tryCatch(exp(log(rr) * dose2), error = function(e) return(Ovariable()))`  
    `}`  
    `tmp <- ERF[ERF$ER_function %in% c("Relative Hill"), ]`  
    `if (nrow(tmp@output) > 0) {`  
        `Imax <- clean(tmp, 1)`  
        `ed50 <- clean(tmp, 2)`  
        `t2 <- tryCatch(1 + (dose * Imax)/(dose + ed50), error = function(e) return(Ovariable()))`  
    `}`  
    `out <- orbind(t1@output, t2@output)`  
    `if (nrow(out) == 0) {`  
        `out <- data.frame(Result = 1)`  
    `}`  
    `return(out)`  
`}`  

Frexposed is the fraction of exposed individuals within the target population. Defaults to 1 but may be indexed by population subgroups.

`frexposed`  
`function (...) `  
`{`  
    `0`  
`}`  

P_illness is the probability of illness. Relevant for microbial infection endpoints. Typically a microbe-specific constant.

`P_illness`  
`function (...) `  
`{`  
    `0`  
`}`  

mc2d is a function that samples the ovariable that describes individuals and then aggregates (typically averages over) the samples to reflect the situation of a defined population or population subgroups. This is done because in disease burden assessments, we are typically interested in population-level uncertainties rather than individual uncertainties.

`mc2d`  
`function (ova, mc2dpar = NULL) `  
`{`  
  `if (is.null(mc2dpar)) `  
    `if (exists("mc2dparam")) `  
      `mc2dpar <- mc2dparam`  
    `else stop("Parameter list mc2dparam missing!\n")`  
  `if (mc2dpar$run2d) {`  
    `ova <- ova * mc2dpar$info`  
    `require(reshape2)`  
    `marg <- setdiff(c(colnames(ova@output)[ova@marginal], `  
      `mc2dpar$newmarginals), "Iter")`  
    `out <- aggregate(result(ova), by = ova@output[colnames(ova@output) %in% `  
      `marg], FUN = function(x) {`  
      `strength <- if (is.null(mc2dpar$strength)) `  
        `length(x)`  
      `else mc2dpar$strength`  
      `apply(array(as.numeric(sample(as.character(x), strength * `  
        `mc2dpar$N2, replace = TRUE)), dim = c(strength, `  
        `mc2dpar$N)), MARGIN = 2, FUN = mc2dpar$fun)`  
    `})`  
    `temp <- melt(out[[length(out)]])`  
    `out[[length(out)]] <- 1:nrow(out)`  
    `colnames(temp) <- c("Nrow", "Iter", "Result")`  
    `out <- merge(out, temp, by.x = "x", by.y = "Nrow")`  
    `out$x <- NULL`  
    `out <- Ovariable(output = out, marginal = colnames(out) %in% `  
      `c(marg, "Iter"))`  
  `}`  
  `else {`  
    `out <- ova`  
  `}`  
  `return(out)`  
`}`  

sumExposcen  subtracts the PAF of BAU scenario from the scenario of interest, thus giving the impact the exposure. The actual subtracting is done after the ovariable is evaluated by using CollapseMarginal (a standard function to manipulate ovariables in OpasnetUtils).

`sumExposcen`  
`function (out) `  
`{`  
  `if ("Exposcen" %in% colnames(out@output)) {`  
    `out <- out * Ovariable(output = data.frame(Exposcen = c("BAU", `  
      `"No exposure"), Result = c(1, -1)), marginal = c(TRUE, `  
      `FALSE))`  
  `}`  
  `return(out)`  
`}`  


PAF is the population attributable fraction, i.e. the fraction of the whole population (not just the exposed) that will get the disease. This contains many parts, which are briefly explained here.
1. Clean function as in RR.
2. ER function for situation where the risk is a linear function (with slope k) of the exposure exceeding threshold and does not depend on background risk.
3. ER function for situation where the risk is a step function and materialises beyond a safe exposure range [lower, upper].
4. RR is converted to PAF using a formula that acknowledges the fraction of exposed.
5. Calculate PAF using function called Beta Poisson approximation.
6. Calculate PAF using function called exact Beta Poisson.
7. Calculate PAF using exponential function.
8. Combine all calculations above (many of them may be empty, depending on ERFs used).
9. Apply function mc2d. See above.
10. Apply function sumExposcen. See above.

`PAF`  
`function (...) `  
`{`  
    `out1 <- out2 <- out3 <- out4 <- out5 <- out6 <- Ovariable()`  
    `clean <- function(ova, obs) {`  
        `parameter <- c("ERF", "Threshold")`  
        `ova <- ova[ova$Observation == parameter[obs], colnames(ova@output) != `  
            `"Observation"]`  
        `colnames(ova@output)[colnames(ova@output) == paste0(ova@name, `  
            `"Result")] <- "Result"`  
        `ova@name <- character()`  
        `return(ova)`  
    `}`  
    `tmp <- ERF[ERF$ER_function %in% c("UR", "CSF", "ERS"), ]`  
    `if (nrow(tmp@output) > 0) {`  
        `k <- clean(tmp, 1)`  
        `threshold <- clean(tmp, 2)`  
        `dose2 <- dose - threshold`  
        `result(dose2) <- pmax(0, result(dose2))`  
        `out1 <- tryCatch(k * dose2 * frexposed/incidence, error = function(e) return(NULL))`  
        `if (is.null(out1)) {`  
            `out1 <- Ovariable()`  
        `}`  
        `else {`  
            `colnames(out1@output)[colnames(out1@output) == paste0(out1@name, `  
                `"Result")] <- "ERF_linResult"`  
            `out1@name <- "ERF_lin"`  
        `}`  
    `}`  
    `tmp <- ERF[ERF$ER_function %in% c("Step", "ADI", "TDI", "TWI", `  
        `"RDI", "NOAEL"), ]`  
    `if (nrow(tmp@output) > 0) {`  
        `upper <- clean(tmp, 1)`  
        `lower <- clean(tmp, 2)`  
        `out2 <- tryCatch(1 - (dose >= lower) * (dose <= upper) * `  
            `frexposed/incidence, error = function(e) return(NULL))`  
        `if (is.null(out2)) {`  
            `out2 <- Ovariable()`  
        `}`  
        `else {`  
            `colnames(out2@output)[colnames(out2@output) == paste0(out2@name, `  
                `"Result")] <- "ERF_stepResult"`  
            `out2@name <- "ERF_step"`  
        `}`  
    `}`  
    `if (nrow(RR@output) == 1 & ncol(RR@output) == 2 & result(RR)[1] == `  
        `1) {`  
        `out3 <- Ovariable()`  
    `}`  
    `else {`  
        `out3 <- frexposed * (RR - 1)`  
        `r <- result(out3)`  
        `result(out3) <- (r > 0) * (r/(r + 1)) + (r <= 0) * r`  
        `colnames(out3@output)[colnames(out3@output) == paste0(out3@name, `  
            `"Result")] <- "ERF_relResult"`  
        `out3@name <- "ERF_rel"`  
    `}`  
    `tmp <- ERF[ERF$ER_function %in% c("beta poisson approximation"), `  
        `]`  
    `if (nrow(tmp@output) > 0) {`  
        `param1 <- clean(tmp, 1)`  
        `param2 <- clean(tmp, 2)`  
        `out4 <- tryCatch((1 - (1 + dose/param2)^(-1 * param1)) * `  
            `frexposed/incidence, error = function(e) return(NULL))`  
        `if (is.null(out4)) {`  
            `out4 <- Ovariable()`  
        `}`  
        `else {`  
            `out4 <- out4 * P_illness`  
            `out4$Response <- NULL`  
            `colnames(out4@output)[colnames(out4@output) == "Illness"] <- "Response"`  
            `colnames(out4@output)[colnames(out4@output) == paste0(out4@name, `  
                `"Result")] <- "ERF_bpaResult"`  
            `out4@name <- "ERF_bpa"`  
        `}`  
    `}`  
    `tmp <- ERF[ERF$ER_function %in% c("exact beta poisson"), `  
        `]`  
    `if (nrow(tmp@output) > 0) {`  
        `param1 <- clean(tmp, 1)`  
        `param2 <- clean(tmp, 2)`  
        `out5 <- tryCatch((1 - exp(-1 * param1/(param1 + param2) * `  
            `dose)) * frexposed/incidence, error = function(e) return(NULL))`  
        `if (is.null(out5)) {`  
            `out5 <- Ovariable()`  
        `}`  
        `else {`  
            `out5 <- out5 * P_illness`  
            `out5$Response <- NULL`  
            `colnames(out5@output)[colnames(out5@output) == "Illness"] <- "Response"`  
            `colnames(out5@output)[colnames(out5@output) == paste0(out5@name, `  
                `"Result")] <- "ERF_ebpResult"`  
            `out5@name <- "ERF_ebp"`  
        `}`  
    `}`  
    `tmp <- ERF[ERF$ER_function %in% c("exponential"), ]`  
    `if (nrow(tmp@output) > 0) {`  
        `k <- clean(tmp, 1)`  
        `out6 <- tryCatch((1 - exp(-1 * k * dose)) * frexposed/incidence, `  
            `error = function(e) return(NULL))`  
        `if (is.null(out6)) {`  
            `out6 <- Ovariable()`  
        `}`  
        `else {`  
            `out6 <- out6 * P_illness`  
            `out6$Response <- NULL`  
            `colnames(out6@output)[colnames(out6@output) == "Illness"] <- "Response"`  
            `colnames(out6@output)[colnames(out6@output) == paste0(out6@name, `  
                `"Result")] <- "ERF_expoResult"`  
            `out6@name <- "ERF_expo"`  
        `}`  
    `}`  
    `out <- Ovariable()`  
    `if (nrow(out1@output) > 0) `  
        `out <- out1`  
    `if (nrow(out2@output) > 0) {`  
        `if (nrow(out@output) > 0) `  
            `out <- OpasnetUtils::combine(out, out2)`  
        `else out <- out2`  
    `}`  
    `if (nrow(out3@output) > 0) {`  
        `if (nrow(out@output) > 0) `  
            `out <- OpasnetUtils::combine(out, out3)`  
        `else out <- out3`  
    `}`  
    `if (nrow(out4@output) > 0) {`  
        `if (nrow(out@output) > 0) `  
            `out <- OpasnetUtils::combine(out, out4)`  
        `else out <- out4`  
    `}`  
    `if (nrow(out5@output) > 0) {`  
        `if (nrow(out@output) > 0) `  
            `out <- OpasnetUtils::combine(out, out5)`  
        `else out <- out5`  
    `}`  
    `if (nrow(out6@output) > 0) {`  
        `if (nrow(out@output) > 0) `  
            `out <- OpasnetUtils::combine(out, out6)`  
        `else out <- out6`  
    `}`  
    `out <- mc2d(out)`  
    `return(sumExposcen(out))`  
`}`  

Population is typically indexed by subgroups.

`population`  
`function (...) `  
`{`  
    `0`  
`}`  

Case_burden is the disease burden of a single case of disease. This may be indexed by population subgroup e.g. age.

`case_burden`  
`function (...) `  
`{`  
    `0`  
`}`  

BoD is the current (observed) burden of disease (measured in disability-adjusted life years or DALYs).

`BoD`  
`function (...) `  
`{`  
    `out <- incidence * population * case_burden`  
    `return(out)`  
`}`  

BoDattr is the burden of disease that can be attributed to the exposure of interest.

`BoDattr`  
`function (...) `  
`{`  
    `out <- BoD * PAF`  
    `return(out)`  
`}`  
