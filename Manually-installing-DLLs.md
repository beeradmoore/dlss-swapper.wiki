> [!NOTE]
> This is intended as a workaround for being unable to download DLLs within DLSS Swapper and the manual import system is still not repaired

You can trick DLSS Swapper into thinking DLLs have been downloaded as there is no record in a database/config file that says a DLL has been downloaded. Instead it just relies on a DLL existing in a specific folder.

This will only work if you are able to download DLSS Swapper DLLs in your browser. See the network tester on the settings page to see if this will work for you.

It is recommended to do this without DLSS Swapper running.

### Where do the files go

If you are using the portable version of the app the `data_path` mentioned below would be the `StoredData` folder within your portable folder. 
If you are using the installer version of the app the `data_path` mentioned below would be `%LOCALAPPDATA%\DLSS Swapper\`.

Different DLLs go to different folders within the above data folder.

| Technology              | Zip Path        |
|-------------------------|-----------------|
| DLSS                    | dlss_zip        |
| DLSS Frame Generation   | dlss_g_zip      |
| DLSS Ray Reconstruction | dlss_d_zip      |
| FSR 3.1 DirectX 12      | fsr_31_dx12_zip |
| FSR 3.1 Vulkan          | fsr_31_vk_zip   |
| XeSS                    | xess_zip        |
| XeLL                    | xell_zip        |
| XeSS Frame Generation   | xess_fg_zip     |


### Where do the files come from

Open the [manifest.json](https://github.com/beeradmoore/dlss-swapper-manifest-builder/blob/main/manifest.json) in your browser and look for the file you want. There will be a `download_url` associated with it. Download that file, and take note of the `version` and `md5_hash` properties.

### Move them to their final destination

Rename the zip to be `{version}_{md5_hash}.zip` and move it to your `{data_path}\{zip_path}\`.

The `{zip_path}` directory may not exist in `{data_path}`, if it doesn't create it now.

### Full example

For this example lets manually install DLSS Frame Generation v310.2.0.0.

Open the [manifest.json](https://github.com/beeradmoore/dlss-swapper-manifest-builder/blob/main/manifest.json) and look for the section for DLSS FG (`dlss_g": [`) and scroll down to the version we want.

```
{
    "version": "310.2.0.0",
    "version_number": 87257251370237952,
    "additional_label": "",
    "md5_hash": "26C2EAFE046CDD403A1850F71186595C",
    "zip_md5_hash": "9CF95F0692EC3E447AE28F61F2B79E23",
    "download_url": "https://dlss-swapper-downloads.beeradmoore.com/dlss_g/nvngx_dlssg_v310.2.0.0.zip",
    "file_description": "NVIDIA DLSS-G MFGLW - DVS PRODUCTION",
    "is_signature_valid": true,
    "is_dev_file": false,
    "file_size": 7595560,
    "zip_file_size": 3791822,
    "dll_source": "NVIDIA Driver"
}
```

Download the file `https://dlss-swapper-downloads.beeradmoore.com/dlss_g/nvngx_dlssg_v310.2.0.0.zip` and rename it `310.2.0.0_26C2EAFE046CDD403A1850F71186595C.zip`. 

For a portable app we would move this to

```
StoredData\dlss_g_zip\310.2.0.0_26C2EAFE046CDD403A1850F71186595C.zip
```

For an installed version of the app we would move this to

```
%LOCALAPPDATA%\DLSS Swapper\dlss_g_zip\310.2.0.0_26C2EAFE046CDD403A1850F71186595C.zip
```

Open DLSS Swapper and check the library to see if it now shows up as if you had downloaded it in DLSS Swapper yourself.