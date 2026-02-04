# My Calibration files for CamillaDSP

This directory contains the calibration files for the CamillaDSP (v3.0).

## Directory structure

The directory structure is as follows:

```
cdsp-calibrations/
├── earphones/
│   └── <Brand>_<Model>/
│       ├── <Brand>-<Model>-<SomeOtherInfo>.wav     # Calibration IR file
│       └── <SomeConfigFile>.yml                    # Configuration file for CamillaDSP (assuming using with MoodeAudio)
├── target/
│   └── <SomeTarget>.wav                            # Target IR file
├── LICENSE
└── README.md
```

### Usage

Example for the MoodeAudio (v10):
1. Open the CamillaDSP settings
2. Scroll down to the "File management" section
3. Click on the "Upload" button below the "Convolution" section
4. Select the `.wav` files in the `earphones` directory
5. Select the `.wav` file in the `target` directory
6. Click on the "Upload" button below the "Configuration" section
7. Select the `.yml` file in the `earphones` directory
8. Scroll up to the "Configuration" section (not in the "File management" section)
9. Choose the uploaded configuration file in the "Signal processing" section
10. Then click on the "APPLY" button

## Disclaimer

These calibration files are provided as-is and without any warranty. Use them at your own risk.

## License

These calibration files are licensed under the [MIT License](https://opensource.org/licenses/MIT).