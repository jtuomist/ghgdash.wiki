This module utilises the code from [Opasnet](http://en.opasnet.org/w/Health_impact_assessment) and it is briefly described here.

![Insight network of health impact assessment](http://en.opasnet.org/en-opwiki/images/a/ac/Health_impact_assessment_model.svg)

## HIA code from Opasnet

`exposure`
`function (...) `
`{`
    `out <- TreatedConcentration * RawConsumption`
    `colnames(out@output)[colnames(out@output) == "Pathogen"] <- "Exposure_agent"`
    `return(out)`
`}`

`BW`
`function (...) `
`{`
    `0`
`}`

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

`ERF`
`function (...) `
`return(ERF_micr)`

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

`frexposed`
`function (...) `
`{`
    `0`
`}`

`P_illness`
`function (...) `
`{`
    `0`
`}`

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

`population`
`function (...) `
`{`
    `0`
`}`

`case_burden`
`function (...) `
`{`
    `0`
`}`

`BoD`
`function (...) `
`{`
    `out <- incidence * population * case_burden`
    `return(out)`
`}`

`BoDattr`
`function (...) `
`{`
    `out <- BoD * PAF`
    `return(out)`
`}`
