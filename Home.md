# MMJLS - Mixed Time Markov Jump Linear Systems

### Parameters of the MMJLS

**Parameter Name** | **Shape**         | **Description**
:----------------- | :---------------- | :--------------
`Ac`               | `(n, n, N)`       | The set of **N** real matrices, parameters of the continuous-time process.
`Ad`               | `(n, n, N)`       | The set of **N** real matrices, parameters of the discrete-time process.
`init_distrib`     | `(1, N)`          | The initial distribution of the Markov states.
`nmarkov`          | `(1, 1)`          | The **N** itself.
`ProbMatrix`       | `(N, N)`          | The discrete-time probability matrix for the Markov chain.
`RateMatrix`       | `(N, N)`          | The continuous-time rate matrix for the Markov chain.
`mu`               | `(1, r)`          | The distribution for the discrete-domain length.
`sigma`            | `(1, 1)`          | The parameter for the exponential distribution of the continuous-domain length.

With `n` standing for the dimension of the variable `x`, state of the system; and `r > 0` is an arbitrary integer.

### Operators and parameters computed based on the parameters

**Parameter Name** | **Shape or type** | **Description**
:----------------- | :---------------- | :--------------
`opAd`             | `(nnN, nnN)`      | Operator `A_1`. See [Costa et al. (2005), Eq. 3.12d](https://doi.org/10.1007/b138575). It evolves the 2nd moment variable **X_i** for all **i** in the Markov state space through discrete-time, as vectorized matrices. 
`opAc`             | `(nnN, nnN)`      | Operator `A`. See [Costa et al. (2013), Eq. 3.25](https://www.doi.org/10.1007/978-3-642-34100-7). It evolves the 2nd moment variable **X_i** for all **i** in the Markov state space through continuous-time, as vectorized matrices.
`opL`              | `(nnN, nnN)`      | Operator that plays the role of the expected action of `opAc` on the MMJLS context.
`opBoldA`          | `(nnN, nnN)`      | Operator that plays the role of the expected action of `opAd` on the MMJLS context.
`opT`              | `(nnN, nnN)`      | Operator that plays the role of both `opL`and `opBoldA`. It is used for stability analysis.
`radiuses`         | `struct(ctime, dtime)` | Struct that computes the largest eigenvalue of the operators of interest.
`opT_is_well_defined` | `(1, 1)`| **Boolean**. There is a condition that makes `opL` to be well defined, and consequently `opT`. This boolean explicit it.
`opT_is_stable`    | `(1, 1)`          | **Boolean**. This boolean explicit whether `opT` is stable (its largest eigenvalue is inside the unit circle).

# Code

> For each of the following functions, you can have more detailed help by typing **help functionName**.

### Data structure, data validation, and data generation

- **[parse_mmjls]** Use this function to parse the [parameters](#Parameters-of-the-MMJLS) of the MMJLS into a struct, with the aforementioned fields. Do it whenever you are sure about the dimension compatibility of the parameters. In case you are not sure, use the next function to validate these parameters and raise the respective errors.

- **[validate_mmjls]** Use this function to parse the [parameters](#Parameters-of-the-MMJLS) of the MMJLS into a struct, with the aforementioned fields. It will raise errors if some data do not make sense or are not compatible.

- **[generate_parameters]** Use this function to generate some valid data for the MMJLS.

- **[generate_parameters_with_T_well_defined]** Use this function to generate some valid data for the MMJLS with a well defined `opT`.

- **[generate_parameters_with_T_stable]** Use this function to generate some valid data for the MMJLS with a stable `opT`.

- **[recompute_parameters]** Use this function whenever you change some of the [parameters](#Parameters-of-the-MMJLS) since it will recompute the operators.

---------------

### Second Moment Variable **Z(r)**

- **[compute_Z]** Use this function to compute the 2nd moment **X** irrespectively of the continuous or discrete domain. This is a discrete process and we call it **Z(r)**. It uses `opT` to compute **Z(r)**.

---------------

### Second Moment Variable **Y(r)**

- **[c_markovch]** This function is used to simulate a continuous-time Markov chain.

- **[d_markovch]** This function is used to simulate a discrete-time Markov chain.

- **[simulate_Yr_once]** Use this function to compute the 2nd moment **X** based on the exponentially distributed length of stay in the continuous domain. This is a discrete process and we call it **Y(r)**. It depends upon the length of stay (time ~ exponential(sigma)). The expected value of **Y(r)** is **Z(r)**. It uses `opAc` and `opAd` to compute **Y(r)**.

- **[simulate_Yr_montecarlo]** Use this function to perform a Monte Carlo simulation to compute the expected value of **Y(r)**. This function just makes calls to the previous one and takes the statistical mean.

---------------

### Domain definition

- **[define_domain]** Use this function to append some data to the Struct gotten from **parse_mmjls** or **validate_mmjls**. These data regard the domain in which you want to perform simulations.

---------------

### MMJLS variable **x(t)**

- **[simulate_x_once]** Use this function to evolve the MMJLS of **x(t)** over time. It uses `Ac` and `Ad` to compute **x(t)**.

- **[simulate_x_montecarlo]**  Use this function to perform a Monte Carlo simulation to compute the expected value of **x(t)**. This function just makes calls to the previous one and takes the statistical mean.


