# Pre-requisites

- Python 3.10 or later is recommended for running the scripts in this repository.
- The following files need to be downloaded and placed in the `data/` directory
  - `nist800-53-r4-mappings.xlsx` from the [center-for-threat-informed-defense/attack-control-framework-mappings](https://github.com/center-for-threat-informed-defense/attack-control-framework-mappings/tree/main/frameworks/attack_10_1/nist800_53_r4) repository.
  - `nist800-53-r5-mappings.xlsx` from the [center-for-threat-informed-defense/attack-control-framework-mappings](https://github.com/center-for-threat-informed-defense/attack-control-framework-mappings/tree/main/frameworks/attack_10_1/nist800_53_r5) repository.

# Run Locally

```bash
  # Install project requirements (in a virtual environment)
  pip install -r requirements.txt

  # Download ATT&CK STIX files. This command comes from https://github.com/mitre-attack/mitreattack-python
  download_attack_stix --stix20 --all -d attack-releases

  # Create ATT&CK changelogs in output/attack-changes/
  python create_attack_changelogs.py

  # Create Excel file based on previous ATT&CK mapping in output/mapping_diff_attack_v<old_version>-v<new_version>.xlsx
  python generate_mapping_excel.py
```