### Overview:
**To be filled for the final evaluation.**

[My PRs](https://github.com/tardis-sn/tardis/pulls?utf8=%E2%9C%93&q=is%3Apr%20author%3Aftsamis) / [open](https://github.com/tardis-sn/tardis/issues?q=is%3Apr+author%3Aftsamis+is%3Aopen) || [My reported issues](https://github.com/tardis-sn/tardis/issues?utf8=%E2%9C%93&q=is%3Aissue%20author%3Aftsamis%20) / [open](https://github.com/tardis-sn/tardis/issues?q=is%3Aissue+author%3Aftsamis+is%3Aopen)

### Pre-GSoC:
* Work on the YAMLLoader as part of the first objective.
* Research JSON Schema and YAML as well as their Python implementations.

### Bonding period:

* *26 Apr:* 
    * Start working on the JSON Schema transcript: [#549](https://github.com/tardis-sn/tardis/pull/549)
    *          Express the `container-property` type to json schema: [#549](https://github.com/tardis-sn/tardis/pull/549)
* *29 Apr - 2 May:* Write tests for Luke's changes on the configuration reader [lukeshingles/#1](https://github.com/lukeshingles/tardis/pull/1)
* *3 May:* Significantly improve the old configuration validator documentation so it can be used as a reference. [#554](https://github.com/tardis-sn/tardis/pull/554)
* *4 May:* Work on the YAMLLoader and make it work with the old validator.
* *6 May:* Express the `quantity_range_sampled` type to JSON schema.
* *9 May:* Work on the PR for the YAMLLoader, apply feedback.
* *10-11 May:* Write a pytest for the YAMLLoader. 
* *11-18 May:* Changes to merge [#555](https://github.com/tardis-sn/tardis/pull/555).
* *13-17 May:* Write a script to transcode the entire configuration definition to JSON Schema.
* *18-20 May:* Start working on the jsonschema validator.

### Coding period
* *23-27 May:* Implement and test the jsonschma validator. Some minor changes in the schema.
* *30 May-3 Jun:* Final changes to the jsonschema validator, got it merged.
* *6 Jun:* Taking over a second project: [TEP002](https://github.com/tardis-sn/tep/blob/master/TEP002_model_hdf5.rst), Introduce a `to_hdf` on the plasma based on @wkerzendorf's [#435](https://github.com/tardis-sn/tardis/pull/555): [#580](https://github.com/tardis-sn/tardis/pull/580), [#586](https://github.com/tardis-sn/tardis/pull/586).
* *7 Jun:* Study the code structure of TARDIS to get a better idea of how the `to_hdf` methods should work.
* *8 Jun:* Implement Filters, a way to select which properties should be stored by the `to_hdf` methods.
* *9-10 Jun:* 
    * Start working on the `MontecarloRunner.to_hdf` method [#584](https://github.com/tardis-sn/tardis/pull/584), [#585](https://github.com/tardis-sn/tardis/pull/585). 
    * Move the `spectrum`, `spectrum_virtual` attributes from `Radial1DModel` to `MontecarloRunner` [#587](https://github.com/tardis-sn/tardis/pull/587).
* *14-15 Jun:* 
    * Start working on the `Radial1DModel.to_hdf` method [#589](https://github.com/tardis-sn/tardis/pull/589). 
    * Create a jupyter notebook demonstrating the usage of `MontecarloRunner.to_hdf` method.
* *16 Jun:*
    * Research about how `pandas.{DataFrame,Series,HDFStore}`s work
* *20 Jun:*
    * Update `Radial1DModel.to_hdf` according to feedback.
    * Commit an initial `Simulation.to_hdf` implementation.
    * [Discuss](https://gitter.im/tardis-sn/tardis?at=57680e766577f032450ce50e) an approach to restructuring the configuration system.
* *22 Jun:*
    * Complete `Simulation.to_hdf` and get it merged. [#596](https://github.com/tardis-sn/tardis/pull/596).
    * Fix and update the tardis_example.tar.gz file [#599](https://github.com/tardis-sn/tardis/pull/599), solving [#577](https://github.com/tardis-sn/tardis/issues/577)
* *23 Jun:*
    * Final changes to the `to_hdf` branch. Ready to merge with master (after conflict solving).
    * Add a jupyter notebook to document the usage of the various `to_hdf` methods. [to_hdf.ipynb](https://github.com/tardis-sn/tardis/blob/to_hdf/docs/notebooks/to_hdf.ipynb)
* *24 Jun:*
    * Play around with SnakeViz, in order to profile the brand new jsonschema implementation of the configuration validator.
* *27 Jun:*
    * Profile the new configuration system implementation (`YAMLLoader`, `DefaultDraft4Validator`) with cProfile (and SnakeViz) and [line_profiler](https://github.com/rkern/line_profiler) to find out that there is a minor ~0.5s slowdown caused by the new implementation.
    * Start a PR about restructuring the model [#608](https://github.com/tardis-sn/tardis/pull/608)
* *28-29 Jun:*
    * Discuss with mentors how the model should be structured.
    * Read some documentation on subclassing `astropy.units.Quantity`, and Python descriptors which both might be useful for creating a `Density` class which would dynamically return a density, whenever evaluated, depending on `time_explosion`.
* *30 Jun:*
    * Do some corrections on the TEP002/to_hdf project. [#617](https://github.com/tardis-sn/tardis/pull/617), [#618](https://github.com/tardis-sn/tardis/pull/618)

**Note: After discussion with my mentor we agreed I could take some time from my project until 11 Jul in order to participate in DebConf16, at Cape Town.**

* *12-13 Jul:*
    * Further work on the cleaned-up Radial1DModel.
* *14-15 Jul:*
    * Some progress on the config_reader cleanup issue [#623](https://github.com/tardis-sn/tardis/pull/623)
    * Open issue [#624](https://github.com/tardis-sn/tardis/issues/624) about range properties representation in the configuration.
* *19 Jul:*
    * Revert adding the property exponent to the exponential density mode
    * Fix older configuration files which mistakenly had this property.
* *20-22 Jul:*
    * Restructure the plasma, which involves replacing LegacyPlasmaArray with an assemble_plasma function. [#635](https://github.com/tardis-sn/tardis/pull/635)
* *25 Jul:*
    * Start designing the Simulation restructure, which should be the final and biggest step for the upstream restructure branch.
    * Open issue [#633](https://github.com/tardis-sn/tardis/issues/633) about discovered misuse of 'none' default values in the configuration.
* *26 Jul:*
    * Adjust MontecarloRunner to the restructured Radial1DModel. [#636](https://github.com/tardis-sn/tardis/pull/636)
    * Troubleshoot `assemble_plasma` failing to properly create a `BasePlasma` instance after testing.
* *27 Jul:*
    * Update [tardis_example.tar.gz](http://opensupernova.org/~ftsamis/tardis_example.tar.gz) which had some outdated commented out properties.
    * More troubleshooting of `assemble_plasma` failing to properly create a `BasePlasma` instance after testing.
* *29 Jul:*
    * Fix `assemble_plasma`.
    * Further work on the `Simulation` restructure.
* *1 Aug:*
    * Fix the `Simulation`'s hold_iterations code logic and logging messages [#638](https://github.com/tardis-sn/tardis/pull/638)
* *3-5 Aug:*
    * Further work on the montecarlo restructuring PR [#636](https://github.com/tardis-sn/tardis/pull/636):
        * Adjust the Cython code of the MontecarloRunner to work with the restructured model and plasma.
        * Remove every usage of the Configuration object from the Cython code.
        * Move all the montecarlo related configuration processing from config_reader to the `MontecarloRunner.from_config` classmethod.
* *8 Aug:*
    * Analyze the JBlues code and discover that the NLTE mode was practically not working. [#635](https://github.com/tardis-sn/tardis/pull/635)
    * Remove LTEJBlues and add JBluesBlackBody and fix the logic behind when the JBluesBlackBody module is added to the plasma.
* *9 Aug:*
    * Make a processing plasma property class for each of the different JBlues instead of having it as an input plasma property. [#635](https://github.com/tardis-sn/tardis/pull/635)
    * Move all the plasma related configuration processing from config_reader to the assemble_plasma function.
* *10-11 Aug:*
    * Minor setback: Locally merge all the restructure PRs, and test them with `tardis_example.yml` as input to find out that a tiny mistake in the Simulation restructure branch ruined the output.
    * After debugging, test again and compare the output of the restructured code with upstream `master`. Everything is working as supposed to, and the outputs are exactly the same.
* *13 Aug:*
    * Add support for the remaining specific density types in the restructured Model. [#632](https://github.com/tardis-sn/tardis/pull/632)
    * Detect an issue where the configuration option `montecarlo.virtual_spectrum_range.num` is not used [#644](https://github.com/tardis-sn/tardis/issues/644)
* *14 Aug:*
    * Add support for reading Model density and velocity from a file in the restructured Model. Adjust the `model_reader` module to achieve that. [#632](https://github.com/tardis-sn/tardis/pull/632)
    * Move all the model related configuration processing from config_reader to the Radial1DModel class.