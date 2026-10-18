[All projects](https://github.com/Roman-HLIS-Cosmology-PIT/PIT-projects/wiki/Home) · [CPP](https://github.com/Roman-HLIS-Cosmology-PIT/PIT-projects/wiki/CPP) · [EP](https://github.com/Roman-HLIS-Cosmology-PIT/PIT-projects/wiki/EP) · [CAS](https://github.com/Roman-HLIS-Cosmology-PIT/PIT-projects/wiki/WG-CAS) · [CPIP](https://github.com/Roman-HLIS-Cosmology-PIT/PIT-projects/wiki/WG-CPIP) · [SCM](https://github.com/Roman-HLIS-Cosmology-PIT/PIT-projects/wiki/WG-SCM)

# SCM1 — Validation of metadetection implementation on IMCOM coadds for the Roman Space Telescope

![Open](https://img.shields.io/static/v1?label=status&message=Open&color=white)

[Update this project](https://github.com/Roman-HLIS-Cosmology-PIT/PIT-projects/issues/new?template=update-project.yml&project_number=SCM1&title=Update+SCM1)

[Claim a CPP](https://github.com/Roman-HLIS-Cosmology-PIT/PIT-projects/issues/new?template=claim-cpp.yml)

**Project kind:** CPP

**Project leads:**

None assigned.

**Working group:** SCM — Shape and Color Measurement

**Deliverables:**

- SCM-3 — Galaxy identification and shape measurement

**Main GitHub repository:** [https://github.com/aguinot/metacoadd](<https://github.com/aguinot/metacoadd>)

**Slack channel:** Not provided

## Project description

This project will demonstrate the capability of our implementation of metadetection on IMCOM coadds. There will be 2 main goals: validate our implementation of metadetection and validate IMCOM coadds as input images for shape measurement. Due to lack of support of python packages originally developed for DES for the duration of the Roman mission, the challenge in adding Roman-specific features to the existing implementation and to prepare the future development of MetaCoaddition, we have decided to make our own customizable implementation of MetaDetection. The first part of the project will consist of preliminary work to validate the method through basic comparison tests with the DES/LSST version of metadetection to validate our work and complementary tests on simple simulations. The second and main part of the project, which is Roman focused, will attempt to validate the IMCOM coadds as reliable input images for shear measurement. We will use the existing 5deg2 simulation (and any new run before the paper is published). The test will focus on the simulated layers with grid simulation to test over-sampling, PSF gaussianization and impact of IMCOM noise properties. We will complement the test by the processing of the “science layer” to provide preliminary numbers on what to expect with future Roman observations: galaxy density, shape noise, additive bias, B-modes, etc.

## Additional information

No additional information provided.

## Contributors

None listed.

## Related links

None provided.

## Open repository issues

[View issues on GitHub](https://github.com/aguinot/metacoadd/issues)

Last refreshed: 2026-10-18 03:52:53 (UTC).

| Issue | Title |
| --- | --- |
| [#30](https://github.com/aguinot/metacoadd/issues/30) | Add suport for HLIS PIT detection |
