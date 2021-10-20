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

- **[parse_mmjls]** Use this function to parse the [parameters](#Parameters-of-the-MMJLS) of the MMJLS into a _*baseline*_ struct, with the aforementioned fields. Do it whenever you are sure about the dimension compatibility of the parameters. In case you are not sure, use the next function to validate these parameters and raise the respective errors.
    ```matlab
    % Type "help parse_mmjls" to get more details
    BaseStruct = parse_mmjls(Ac, Ad, RateMatrix, ProbMatrix, initial_distrib, mu, sigma)
    

    % Example. This is the basic data structure.
    BaseStruct = 

    struct with fields:

                  sigma: 9.1000
                     Ac: [2×2×9 double]
                     Ad: [2×2×9 double]
                nmarkov: 9
             RateMatrix: [9×9 double]
             ProbMatrix: [9×9 double]
           init_distrib: [9×1 double]
                     mu: [98×1 double]
                   opAd: [36×36 double]
                   opAc: [36×36 double]
                    opL: [36×36 double]
                opBoldA: [36×36 double]
    opT_is_well_defined: 1
                    opT: [36×36 double]
               radiuses: [1×1 struct]
          opT_is_stable: 1
    ```

- **[validate_mmjls]** Use this function to parse the [parameters](#Parameters-of-the-MMJLS) of the MMJLS into a struct, with the aforementioned fields. It will raise errors if some data do not make sense or are not compatible.
    ```matlab
    BaseStruct = validate_mmjls(Ac, Ad, RateMatrix, ProbMatrix, initial_distrib, mu, sigma)
    ```

- **[generate_parameters]** Use this function to generate some valid data for the MMJLS.
    ```matlab
    BaseStruct = generate_parameters()
    BaseStruct = generate_parameters(n_markov)
    BaseStruct = generate_parameters(n_markov, sigma)
    BaseStruct = generate_parameters([], sigma)
    ```

- **[generate_parameters_with_T_well_defined]** Use this function to generate some valid data for the MMJLS with a well defined `opT`.
    ```matlab
    BaseStruct = generate_parameters_with_T_well_defined()
    BaseStruct = generate_parameters_with_T_well_defined(n_markov)
    BaseStruct = generate_parameters_with_T_well_defined(n_markov, sigma)
    BaseStruct = generate_parameters_with_T_well_defined([], sigma)
    ```

- **[generate_parameters_with_T_stable]** Use this function to generate some valid data for the MMJLS with a stable `opT`.
    ```matlab
    BaseStruct = generate_parameters_with_T_stable()
    BaseStruct = generate_parameters_with_T_stable(n_markov)
    BaseStruct = generate_parameters_with_T_stable(n_markov, sigma)
    BaseStruct = generate_parameters_with_T_stable([], sigma)
    ```

- **[recompute_parameters]** Use this function whenever you change some of the [parameters](#Parameters-of-the-MMJLS) since it will recompute the operators.
    ```matlab
    BaseStruct = recompute_parameters(BaseStruct)
    BaseStruct = recompute_parameters(BaseStruct, needs_validation)
    ```

---------------

### Second Moment Variable **Z(r)**

- **[compute_Z]** Use this function to compute the 2nd moment **X** irrespectively of the continuous or discrete domain. This is a discrete process and we call it **Z(r)**. It uses `opT` to compute **Z(r)**.
    ```matlab
    Struct = compute_Z(BaseStruct, [], n_steps)
    Struct = compute_Z(BaseStruct, x0, n_steps)

    % Example
    Struct  = 

      struct with fields:

               values: [36×11 double]
            shape_vec: [36 11]
           shape_full: [2 2 9 11]
        trace_indexes: [2×9 double]
                   x0: [2×1 double]
    ```

---------------

### Second Moment Variable **Y(r)**

- **[c_markovch]** This function is used to simulate a continuous-time Markov chain.
    ```matlab
    Struct = c_markovc(RateMatrix, t_max, init_state)
    Struct = c_markovc(RateMatrix, t_max, [], init_distrib)
    Struct = c_markovc(RateMatrix, t_max, [], init_distrib, truncate)
    Struct = c_markovc(RateMatrix, t_max, init_state, [], truncate)

    % Example 
    Struct  = 

      struct with fields:

                  states: [1 2 3 8]
                   times: [0 0.3691 0.6628 5.0036]
        cumulative_times: [0 0.3691 1.0320 6.0356]
    ```

- **[d_markovch]** This function is used to simulate a discrete-time Markov chain.
    ```matlab
    MarkovStatesArray = d_markovch(ProbMatrix, t_max)
    MarkovStatesArray = d_markovch(ProbMatrix, t_max, init_state)
    MarkovStatesArray = d_markovch(ProbMatrix, t_max, [], init_distrib)

    % Example
    MarkovStatesArray =

         3     1     6     2     6     5     7     2     5     7     1
    ```
- **[simulate_Yr_once]** Use this function to compute the 2nd moment **X** based on the exponentially distributed length of stay in the continuous domain. This is a discrete process and we call it **Y(r)**. It depends upon the length of stay (time ~ exponential(sigma)). The expected value of **Y(r)** is **Z(r)**. It uses `opAc` and `opAd` to compute **Y(r)**.
    ```matlab
    Struct = simulate_Yr_once(BaseStruct, x0, n_switch_times)
    Struct = simulate_Yr_once(BaseStruct, [], n_switch_times)

    % Example
    Struct = 

      struct with fields:

               values: [36×11 double]
            shape_vec: [36 11]
           shape_full: [2 2 9 11]
        trace_indexes: [2×9 double]
                   x0: [2×1 double]
    ```

- **[simulate_Yr_montecarlo]** Use this function to perform a Monte Carlo simulation to compute the expected value of **Y(r)**. This function just makes calls to the previous one and takes the statistical mean.
    ```matlab
    Struct = simulate_Yr_montecarlo(BaseStruct, x0, n_switch_times, MC)
    Struct = simulate_Yr_montecarlo(BaseStruct, [], n_switch_times, MC)

    % Example
    Struct = 

      struct with fields:

               values: [36×11 double]
            shape_vec: [36 11]
           shape_full: [2 2 9 11]
        trace_indexes: [2×9 double]
                   x0: [2×1 double]
                   MC: 10000
    ```
---------------

### Domain definition

- **[define_domain]** Use this function to append some data to the Struct gotten from **parse_mmjls** or **validate_mmjls**. These data regard the domain in which you want to perform simulations.
    ```matlab
    BaseStruct = define_domain(BaseStruct, t_max, c_sampling_time)
    BaseStruct = define_domain(BaseStruct, t_max, c_sampling_time, d_sampling_time)

    % Example
    BaseStruct  = 

      struct with fields:

                      sigma: 9.1000
                         Ac: [2×2×9 double]
                         Ad: [2×2×9 double]
                           .
                           .
                           .
              opT_is_stable: 1

                time_domain: [1×1 struct]
                     opAc_d: [36×36 double]
                       Ac_d: [2×2×9 double]
    ```

---------------

### MMJLS variable **x(t)**

- **[simulate_x_once]** Use this function to evolve the MMJLS of **x(t)** over time. It uses `Ac` and `Ad` to compute **x(t)**.
   ```matlab
   Struct = simulate_x_once(BaseStruct, x0)
   Struct = simulate_x_once(BaseStruct, [])
   Struct = simulate_x_once(BaseStruct, x0, get_only_x)
   Struct = simulate_x_once(BaseStruct, [], get_only_x)

   % Example
   Struct = 

     struct with fields:

              x: [2×1063 double]
       c_domain: [1×1063 double]
       d_domain: [1×1063 double]
       c_states: [1×1063 double]
       d_states: [1×1063 double]
         norm_x: [1×1063 double]

   % Retrieving the full domain, not partitioned by NaN
   domain = unique([Struct.c_domain, Struct.d_domain]); 
   domain(isnan(domain)) = [];
   ```

- **[simulate_x_montecarlo]**  Use this function to perform a Monte Carlo simulation to compute the expected value of **x(t)**. This function just makes calls to the previous one and takes the statistical mean.
   ```matlab
   Struct = simulate_x_montecarlo(BaseStruct, x0, MC)
   Struct = simulate_x_montecarlo(BaseStruct, [], MC)

   % Example
   Struct = 

     struct with fields:

           MC: 10000
            x: [2×10001 double]
       norm_x: [1×10001 double]
       domain: [1×10001 double]
   ```


