# psa-nac-firmware-reverse-engineering

## Scripts usage

### Decrypt firmware files
    tar xvf PSA_ovip-int-firmware-version_21-08-25-12_NAC-r0_NAC_EUR_WAVE2.tar
	bash ./Scripts/decrypt_SWL.sh SWL/ ./Firmware_Keys/WAVE2/21.08.25-12-r0.key

### Decrypt single firmware file
    bash ./Scripts/decrypt_smime_file.sh ui-app-data-resource.tar.gz ./Firmware_Keys/WAVE2/21.08.25-12-r0.key
	
### Mount rootfs (once decrypted)
    bash ./Scripts/mount_ubifs_nac.sh rootfs.fsn
    ls -l /mnt/ubifs

## Download links

Each archive contains one update package `SWL/<updateID>/`. Its media header
`SWL/<updateID>/MediaHeader/MediaVersion.ini` is S/MIME signed (detached PKCS#7, RSA-2048 /
SHA-256) by `CN=Continental / NAC / 1`; Chinese releases are signed by the same name under a
DPCA/CAPSA CA, and RCC releases by `CN=Continental / RCC / 1`.

**valid** means the signature verifies **and** the signing certificate is inside its validity
period (checked 2026-12-25). A head unit rejects a package whose signing certificate has
expired, and PSA re-publishes some releases with a fresher certificate under the same update ID:
the same firmware can install from one URL and be rejected from another. Check both lines.

Links marked **PSA PreProd** come from PSA's software-update staging tree and carry the same
package as the release; they are named after the update ID, so the version is given in the
Archive column.

### WAVE1

| Archive | Update ID | Download | Signature valid from | Valid to | Valid? | Reason |
| - | - | - | - | - | - | - |
| `PSA_ovip-int-firmware-version_7-3-1-r1_NAC_EUR_WAVE1.tar` | `001315031548167166` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_7-3-1-r1_NAC_EUR_WAVE1.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_7-3-1-R1_.tar` | `001315031475762081` | [CloudFront](https://ds4emloty3shq.cloudfront.net/CONTINENTAL/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_7-3-1-R1_.tar) | 2015-09-22 | 2018-09-22 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_7-1-4.tar` | `001315031461592284` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/CONTINENTAL/ovip-int-firmware-version/PSA_ovip-int-firmware-version_7-1-4.tar) | 2015-09-22 | 2018-09-22 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_7-0-4.tar` | `001315031456818892` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC/CONTINENTAL/ovip-int-firmware-version/PSA_ovip-int-firmware-version_7-0-4.tar) | 2015-09-22 | 2018-09-22 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_6-14-6.tar` | `001315031453113275` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC/CONTINENTAL/ovip-int-firmware-version/PSA_ovip-int-firmware-version_6-14-6.tar) | 2015-09-22 | 2018-09-22 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_6-10-4.tar` | `001315031449488209` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC/CONTINENTAL/ovip-int-firmware-version/PSA_ovip-int-firmware-version_6-10-4.tar) | 2015-09-22 | 2018-09-22 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_6-8-4.tar` | `001315031448273734` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC/CONTINENTAL/ovip-int-firmware-version/PSA_ovip-int-firmware-version_6-8-4.tar) | 2015-09-22 | 2018-09-22 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_6-6-6.tar` | `001315031447150244` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC/CONTINENTAL/ovip-int-firmware-version/PSA_ovip-int-firmware-version_6-6-6.tar) | 2015-09-22 | 2018-09-22 | ❌ | certificate expired |

### WAVE2

| Archive | Update ID | Download | Signature valid from | Valid to | Valid? | Reason |
| - | - | - | - | - | - | - |
| `PSA_ovip-int-firmware-version_21-08-90-52_NAC-r0_NAC_EUR_WAVE2.tar` | `001315031666020829` | [CloudFront](https://ds4emloty3shq.cloudfront.net/CONTINENTAL/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_21-08-90-52_NAC-r0_NAC_EUR_WAVE2.tar) | 2023-11-08 | 2026-11-08 | ❌ | certificate expired |
| `21.08.89.52_NAC-r0` | `001315031615198328` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031615198328.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `21.08.88.22_NAC-r0` | `001315031614154168` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031614154168.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_21-08-87-32_NAC-r1_NAC_EUR_WAVE2.tar` | `001315031613548831` | [CloudFront](https://ds4emloty3shq.cloudfront.net/CONTINENTAL/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_21-08-87-32_NAC-r1_NAC_EUR_WAVE2.tar) | 2025-11-18 | 2028-11-18 | ❌ | signature does not match the file |
| `21.08.87.32_NAC-r0` | `001315031612436595` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031612436595.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_21-08-84-12_NAC-r0_NAC_EUR_WAVE2.tar` | `001315031601451350` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_21-08-84-12_NAC-r0_NAC_EUR_WAVE2.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `21.08.84.12_NAC-r0` | `001315031601451350` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031601451350.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `21.08.83.54_NAC-r0` | `001315031600678469` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031600678469.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `21.08.83.52_NAC-r1` | `001315031600168082` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031600168082.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `21.08.83.52_NAC-r0` | `001315031596697236` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031596697236.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `21.08.82.22_NAC-r0` | `001315031590581620` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031590581620.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `21.08.78.22_NAC-r0` | `001315031588605516` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031588605516.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `21.07.17.02_NAC-r1` | `001315031579772106` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031579772106.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `21.08.63.42_NAC-r1` | `001315031579605304` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031579605304.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_21-08-25-12_NAC-r0_NAC_EUR_WAVE2.tar` | `001315031579159852` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_21-08-25-12_NAC-r0_NAC_EUR_WAVE2.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_21-08-24-12_NAC-r1_NAC_EUR_WAVE2.tar` | `001315031576311163` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_21-08-24-12_NAC-r1_NAC_EUR_WAVE2.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_21-08-22-32_NAC-r1_NAC_EUR_WAVE2.tar` | `001315031563976162` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_21-08-22-32_NAC-r1_NAC_EUR_WAVE2.tar) | 2017-11-17 | 2020-11-17 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_21-07-67-32_NAC-r0_NAC_EUR_WAVE2.tar` | `001315031551279802` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_21-07-67-32_NAC-r0_NAC_EUR_WAVE2.tar) | 2017-11-17 | 2020-11-17 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_21-07-16-32_NAC-r0_NAC_EUR_WAVE2.tar` | `001315031524207679` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_21-07-16-32_NAC-r0_NAC_EUR_WAVE2.tar) | 2017-11-17 | 2020-11-17 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_21-06-47-34_NAC-r0_NAC_EUR_WAVE2.tar` | `001315031511946541` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_21-06-47-34_NAC-r0_NAC_EUR_WAVE2.tar) | 2017-11-17 | 2020-11-17 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_21-05-90-42_NAC-r1_NAC_EUR_WAVE2.tar` | `001315031501521229` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_21-05-90-42_NAC-r1_NAC_EUR_WAVE2.tar) | 2015-09-22 | 2018-09-22 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_21-05-82-12_NAC-r0_NAC_EUR_WAVE2.tar` | `001315031496131446` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_21-05-82-12_NAC-r0_NAC_EUR_WAVE2.tar) | 2015-09-22 | 2018-09-22 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_21-05-78-22_NAC-r0_NAC_EUR_WAVE2.tar` | `001315031493884410` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_21-05-78-22_NAC-r0_NAC_EUR_WAVE2.tar) | 2015-09-22 | 2018-09-22 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_21-05-68-24_NAC-r0_NAC_EUR_WAVE2.tar` | `001315031487843893` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_21-05-68-24_NAC-r0_NAC_EUR_WAVE2.tar) | 2015-09-22 | 2018-09-22 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_21-04-62-54-R0_NAC_EUR_WAVE2.tar` | `001315031486085746` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/CONTINENTAL/ovip-int-firmware-version/PSA_ovip-int-firmware-version_21-04-62-54-R0_NAC_EUR_WAVE2.tar) | 2015-09-22 | 2018-09-22 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_5-15-45-32-R0_NAC_EUR_WAVE2.tar` | `001315031478773077` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/CONTINENTAL/ovip-int-firmware-version/PSA_ovip-int-firmware-version_5-15-45-32-R0_NAC_EUR_WAVE2.tar) | 2015-09-22 | 2018-09-22 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_5-15-37-32-R0_NAC_EUR_WAVE2.tar` | `001315031474016841` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/CONTINENTAL/ovip-int-firmware-version/PSA_ovip-int-firmware-version_5-15-37-32-R0_NAC_EUR_WAVE2.tar) | 2015-09-22 | 2018-09-22 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_5-15-24-56-R0.tar` | `001315031466774713` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/CONTINENTAL/ovip-int-firmware-version/PSA_ovip-int-firmware-version_5-15-24-56-R0.tar) | 2015-09-22 | 2018-09-22 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_5-15-22-42-R0.tar` | `001315031465312978` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/CONTINENTAL/ovip-int-firmware-version/PSA_ovip-int-firmware-version_5-15-22-42-R0.tar) | 2015-09-22 | 2018-09-22 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_21-04-62-52-R0_NAC_EUR_WAVE2.tar` | `001315031484654076` | DELETED BY PSA | 2015-09-22 | 2018-09-22 | ❌ | certificate expired · no longer served |
| `PSA_ovip-int-firmware-version_21-05-65-32_NAC-R0_NAC_EUR_WAVE2.tar` | `001315031486100876` | DELETED BY PSA | 2015-09-22 | 2018-09-22 | ❌ | certificate expired · no longer served |

### WAVE3

| Archive | Update ID | Download | Signature valid from | Valid to | Valid? | Reason |
| - | - | - | - | - | - | - |
| `PSA_ovip-int-firmware-version_42-03-33-42_NAC-r0_NAC_EUR_WAVE3.tar` | `001315031622734386` | [CloudFront](https://ds4emloty3shq.cloudfront.net/CONTINENTAL/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_42-03-33-42_NAC-r0_NAC_EUR_WAVE3.tar) | 2025-11-18 | 2028-11-18 | ✅ | — |
| `PSA_ovip-int-firmware-version_42-01-72-32_NAC-r0_NAC_EUR_WAVE3.tar` | `001315031584973470` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_42-01-72-32_NAC-r0_NAC_EUR_WAVE3.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_31-09-46-62_NAC-r0_NAC_EUR_WAVE3.tar` | `001315031542612351` | [CloudFront](https://ds4emloty3shq.cloudfront.net/CONTINENTAL/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_31-09-46-62_NAC-r0_NAC_EUR_WAVE3.tar) | 2017-11-17 | 2020-11-17 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_31-08-05-86_NAC-r0_NAC_EUR_WAVE3.tar` | `001315031526373072` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_31-08-05-86_NAC-r0_NAC_EUR_WAVE3.tar) | 2017-11-17 | 2020-11-17 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_30-05-50-42_NAC-r0_NAC_EUR_WAVE3.tar` | `001315031513593680` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_30-05-50-42_NAC-r0_NAC_EUR_WAVE3.tar) | 2017-11-17 | 2020-11-17 | ❌ | certificate expired |

### WAVE4

| Archive | Update ID | Download | Signature valid from | Valid to | Valid? | Reason |
| - | - | - | - | - | - | - |
| `PSA_ovip-int-firmware-version_44-06-44-22_NAC-r1_NAC_EUR_WAVE4.tar` | `001315031788267414` | [CloudFront](https://ds4emloty3shq.cloudfront.net/CONTINENTAL/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_44-06-44-22_NAC-r1_NAC_EUR_WAVE4.tar) | 2025-11-18 | 2028-11-18 | ✅ | — |
| `44.07.33.32_NAC-r0` | `001315031692686757` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031692686757.tar) | 2025-11-18 | 2028-11-18 | ✅ | — |
| `PSA_ovip-int-firmware-version_44-07-33-32_NAC-r0_NAC_EUR_WAVE4.tar` | `001315031692686757` | [CloudFront](https://ds4emloty3shq.cloudfront.net/CONTINENTAL/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_44-07-33-32_NAC-r0_NAC_EUR_WAVE4.tar) | 2025-11-18 | 2028-11-18 | ❌ | signature does not match the file |
| `44.07.30.52_NAC-r0` | `001315031690989825` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031690989825.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `44.07.25.42_NAC-r0` | `001315031687506632` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031687506632.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `44.07.24.42_NAC-r0` | `001315031687189469` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031687189469.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `42.03.31.42_NAC-r0` | `001315031683790570` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031683790570.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_44-07-05-22_NAC-r0_NAC_EUR_WAVE4.tar` | `001315031675246547` | [CloudFront](https://ds4emloty3shq.cloudfront.net/CONTINENTAL/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_44-07-05-22_NAC-r0_NAC_EUR_WAVE4.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `44.07.05.22_NAC-r0` | `001315031675246547` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031675246547.tar) | 2023-11-08 | 2026-11-08 | ❌ | certificate expired |
| `44.07.03.22_NAC-r0` | `001315031674650771` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031674650771.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_44-06-44-22_NAC-r0_NAC_EUR_WAVE4.tar` | `001315031671116172` | [CloudFront](https://ds4emloty3shq.cloudfront.net/CONTINENTAL/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_44-06-44-22_NAC-r0_NAC_EUR_WAVE4.tar) | 2025-11-18 | 2028-11-18 | ❌ | signature does not match the file |
| `44.06.48.42_NAC-r0` | `001315031670423410` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031670423410.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `44.06.43.52_NAC-r0` | `001315031666967612` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031666967612.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `44.06.42.32_NAC-r0` | `001315031666252469` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031666252469.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `44.05.33.42_NAC-r0` | `001315031661241150` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031661241150.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `43.05.43.12_NAC-r0` | `001315031658128913` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031658128913.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `44.04.25.52_NAC-r0` | `001315031656610946` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031656610946.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `44.03.20.32_NAC-r0` | `001315031652957882` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031652957882.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `43.04.27.54_NAC-r0` | `001315031650962801` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031650962801.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_44-02-16-52_NAC-r0_NAC_EUR_WAVE4.tar` | `001315031650642080` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_44-02-16-52_NAC-r0_NAC_EUR_WAVE4.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_44-02-13-12_NAC-r0_NAC_EUR_WAVE4.tar` | `001315031648540638` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_44-02-13-12_NAC-r0_NAC_EUR_WAVE4.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `43.05.42.52_NAC-r0` | `001315031646039497` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031646039497.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `43.05.42.32_NAC-r0` | `001315031645700226` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031645700226.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `43.05.41.12_NAC-r0` | `001315031644940368` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031644940368.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `43.04.27.02_NAC-r0` | `001315031643204228` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031643204228.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `43.04.27.52_NAC-r0` | `001315031642784110` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031642784110.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `43.05.40.62_NAC-r0` | `001315031634640338` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031634640338.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `43.05.40.52_NAC-r0` | `001315031633961767` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031633961767.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `43.04.26.54_NAC-r0` | `001315031628839675` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031628839675.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `43.04.26.52_NAC-r0` | `001315031625645339` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031625645339.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `43.03.20.54_NAC-r0` | `001315031623848877` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031623848877.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_42-03-33-42_NAC-r0_NAC_EUR_WAVE4.tar` | `001315031622725679` | [CloudFront](https://ds4emloty3shq.cloudfront.net/CONTINENTAL/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_42-03-33-42_NAC-r0_NAC_EUR_WAVE4.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `43.03.20.52_NAC-r0` | `001315031622625229` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031622625229.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `42.03.31.32_NAC-r1` | `001315031613660269` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031613660269.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `42.03.32.04_NAC-r1` | `001315031613570803` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031613570803.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `42.03.32.04_NAC-r0` | `001315031613485614` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031613485614.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `42.03.32.02_NAC-r0` | `001315031605865479` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031605865479.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `42.03.42.42_NAC-r0` | `001315031603370425` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031603370425.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_42-03-31-32_NAC-r0_NAC_EUR_WAVE4.tar` | `001315031596556696` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_42-03-31-32_NAC-r0_NAC_EUR_WAVE4.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `42.03.21.12_NAC-r0` | `001315031589962937` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031589962937.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-version_42-01-72-32_NAC-r0_NAC_EUR_WAVE4.tar` | `001315031584967617` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_EU/ovip-int-firmware-version/PSA_ovip-int-firmware-version_42-01-72-32_NAC-r0_NAC_EUR_WAVE4.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `42.01.21.42_NAC-r0` | `001315031579713873` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031579713873.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `40.04.20.22_NAC-r0` | `001315031579620577` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031579620577.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `42.01.37.32_NAC-r2` | `001315031576076119` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031576076119.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `42.01.37.32_NAC-r1` | `001315031573117175` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031573117175.tar) | 2017-11-17 | 2020-11-17 | ❌ | certificate expired |
| `40.04.33.12_NAC-r0` | `001315031566199122` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-version_001315031566199122.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |

### AIO_LATAM

| Archive | Update ID | Download | Signature valid from | Valid to | Valid? | Reason |
| - | - | - | - | - | - | - |
| `67.02.45.12_NAC-r0 *` | `001317651668006860` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-nac-aio-latam_001317651668006860.tar) | 2021-11-03 | 2024-11-03 | ❌ | certificate expired |
| `67.02.24.22_NAC-r0 *` | `001317651585056779` | [PSA PreProd](https://majestic-web.mpsa.com/nas/eu/mjb00/PSA/mjbsu/MJBSU_ovip-int-firmware-nac-aio-latam_001317651585056779.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-nac-aio-latam_67-02-23-52_NAC-r0_NAC_AIO_LATAM_WAVE1.tar` | `001317651560332812` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_AIO_LATAM/ovip-int-firmware-nac-aio-latam/PSA_ovip-int-firmware-nac-aio-latam_67-02-23-52_NAC-r0_NAC_AIO_LATAM_WAVE1.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-nac-aio-latam_67-01-62-52_NAC-r0_NAC_AIO_LATAM_WAVE1.tar` | `001317651547281646` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_AIO_LATAM/ovip-int-firmware-nac-aio-latam/PSA_ovip-int-firmware-nac-aio-latam_67-01-62-52_NAC-r0_NAC_AIO_LATAM_WAVE1.tar) | 2019-11-13 | 2022-11-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-nac-aio-latam_65-07-68-22_NAC-r0_NAC_AIO_LATAM_WAVE1.tar` | `001317651519295903` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_AIO_LATAM/ovip-int-firmware-nac-aio-latam/PSA_ovip-int-firmware-nac-aio-latam_65-07-68-22_NAC-r0_NAC_AIO_LATAM_WAVE1.tar) | 2017-11-17 | 2020-11-17 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-nac-aio-latam_65-06-41-22_NAC-r0_NAC_AIO_LATAM_WAVE1.tar` | `001317651507891983` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_AIO_LATAM/ovip-int-firmware-nac-aio-latam/PSA_ovip-int-firmware-nac-aio-latam_65-06-41-22_NAC-r0_NAC_AIO_LATAM_WAVE1.tar) | 2015-09-22 | 2018-09-22 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-nac-aio-latam_65-05-24-42_NAC-r0_NAC_AIO_LATAM_WAVE1.tar` | `001317651497874372` | [PSA](https://majestic-web.mpsa.com/nas/eu/mjb00/NAC_AIO_LATAM/ovip-int-firmware-nac-aio-latam/PSA_ovip-int-firmware-nac-aio-latam_65-05-24-42_NAC-r0_NAC_AIO_LATAM_WAVE1.tar) | 2015-09-22 | 2018-09-22 | ❌ | certificate expired |

### WAVE2_CN

| Archive | Update ID | Download | Signature valid from | Valid to | Valid? | Reason |
| - | - | - | - | - | - | - |
| `PSA_ovip-int-firmware-nac-dpca_22-07-88-42_NAC-r0_NAC_CN_WAVE2.tar` | `001315201563355623` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/NAC_DPCA/ovip-int-firmware-nac-dpca/PSA_ovip-int-firmware-nac-dpca_22-07-88-42_NAC-r0_NAC_CN_WAVE2.tar) | 2023-03-13 | 2026-03-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-rcc-dpca_22-07-88-52_RCC-r0_RCC_CN_WAVE2.20.tar` | `001315211563370059` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/RCC_DPCA/ovip-int-firmware-rcc-dpca/PSA_ovip-int-firmware-rcc-dpca_22-07-88-52_RCC-r0_RCC_CN_WAVE2.20.tar) | 2023-03-13 | 2026-03-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-nac-dpca_22-07-26-32_NAC-r0_NAC_CN_WAVE2.tar` | `001315201532337883` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/NAC_DPCA/ovip-int-firmware-nac-dpca/PSA_ovip-int-firmware-nac-dpca_22-07-26-32_NAC-r0_NAC_CN_WAVE2.tar) | 2019-03-13 | 2022-03-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-rcc-dpca_22-07-27-42_RCC-r0_RCC_CN_WAVE2.20.tar` | `001315211532354972` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/RCC_DPCA/ovip-int-firmware-rcc-dpca/PSA_ovip-int-firmware-rcc-dpca_22-07-27-42_RCC-r0_RCC_CN_WAVE2.20.tar) | 2019-03-13 | 2022-03-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-nac-capsa_22-07-26-32_NAC-r0_NAC_CN_WAVE2.tar` | `001315221532339711` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/NAC_CAPSA/ovip-int-firmware-nac-capsa/PSA_ovip-int-firmware-nac-capsa_22-07-26-32_NAC-r0_NAC_CN_WAVE2.tar) | 2019-03-13 | 2022-03-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-rcc-capsa_22-07-27-42_RCC-r0_RCC_CN_WAVE2.20.tar` | `001315231532356817` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/RCC_CAPSA/ovip-int-firmware-rcc-capsa/PSA_ovip-int-firmware-rcc-capsa_22-07-27-42_RCC-r0_RCC_CN_WAVE2.20.tar) | 2019-03-13 | 2022-03-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-nac-dpca_22.06.49.42_NAC-r0_NAC_CN_WAVE2.tar` | `001315201513604494` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/NAC_DPCA/ovip-int-firmware-nac-dpca/PSA_ovip-int-firmware-nac-dpca_22.06.49.42_NAC-r0_NAC_CN_WAVE2.tar) | 2016-03-23 | 2019-03-23 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-nac-capsa_22.06.49.42_NAC-r0_NAC_CN_WAVE2.tar` | `001315221513604356` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/NAC_CAPSA/ovip-int-firmware-nac-capsa/PSA_ovip-int-firmware-nac-capsa_22.06.49.42_NAC-r0_NAC_CN_WAVE2.tar) | 2016-04-19 | 2019-04-19 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-rcc-dpca_22.06.49.42_RCC-r0_RCC_CN_WAVE2.20.tar` | `001315211513010792` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/RCC_DPCA/ovip-int-firmware-rcc-dpca/PSA_ovip-int-firmware-rcc-dpca_22.06.49.42_RCC-r0_RCC_CN_WAVE2.20.tar) | 2016-04-19 | 2019-04-19 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-rcc-capsa_22.06.49.42_RCC-r0_RCC_CN_WAVE2.20.tar` | `001315231513011083` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/RCC_CAPSA/ovip-int-firmware-rcc-capsa/PSA_ovip-int-firmware-rcc-capsa_22.06.49.42_RCC-r0_RCC_CN_WAVE2.20.tar) | 2016-04-19 | 2019-04-19 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-rcc-dpca_22-06-38-52_RCC-r0_RCC_CN_WAVE2.20.tar` | `001315211506420214` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/RCC_DPCA/ovip-int-firmware-rcc-dpca/PSA_ovip-int-firmware-rcc-dpca_22-06-38-52_RCC-r0_RCC_CN_WAVE2.20.tar) | 2016-04-19 | 2019-04-19 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-rcc-capsa_22-06-38-52_RCC-r0_RCC_CN_WAVE2.20.tar` | `001315231506421231` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/RCC_CAPSA/ovip-int-firmware-rcc-capsa/PSA_ovip-int-firmware-rcc-capsa_22-06-38-52_RCC-r0_RCC_CN_WAVE2.20.tar) | 2016-04-19 | 2019-04-19 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-nac-dpca_22-06-36-44_NAC-r0_NAC_CN_WAVE2.tar` | `001315201505293052` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/NAC_DPCA/ovip-int-firmware-nac-dpca/PSA_ovip-int-firmware-nac-dpca_22-06-36-44_NAC-r0_NAC_CN_WAVE2.tar) | 2016-03-23 | 2019-03-23 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-nac-capsa_22-06-36-44_NAC-r0_NAC_CN_WAVE2.tar` | `001315221505293772` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/NAC_CAPSA/ovip-int-firmware-nac-capsa/PSA_ovip-int-firmware-nac-capsa_22-06-36-44_NAC-r0_NAC_CN_WAVE2.tar) | 2016-04-19 | 2019-04-19 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-nac-dpca_22-06-17-42_NAC-r0_NAC_CN_WAVE2.tar` | `001315201493819299` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/NAC_DPCA/ovip-int-firmware-nac-dpca/PSA_ovip-int-firmware-nac-dpca_22-06-17-42_NAC-r0_NAC_CN_WAVE2.tar) | 2016-03-23 | 2019-03-23 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-rcc-dpca_22-06-17-42_RCC-r0_RCC_CN_WAVE2.tar` | `001315211493819486` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/RCC_DPCA/ovip-int-firmware-rcc-dpca/PSA_ovip-int-firmware-rcc-dpca_22-06-17-42_RCC-r0_RCC_CN_WAVE2.tar) | 2016-04-19 | 2019-04-19 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-rcc-capsa_22-06-17-42_RCC-r0_RCC_CN_WAVE2.tar` | `001315231493822736` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/RCC_CAPSA/ovip-int-firmware-rcc-capsa/PSA_ovip-int-firmware-rcc-capsa_22-06-17-42_RCC-r0_RCC_CN_WAVE2.tar) | 2016-04-19 | 2019-04-19 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-nac-dpca_22-05-69-42_NAC-r0_NAC_CN_WAVE2.tar` | `001315201488808311` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/NAC_DPCA/ovip-int-firmware-nac-dpca/PSA_ovip-int-firmware-nac-dpca_22-05-69-42_NAC-r0_NAC_CN_WAVE2.tar) | 2016-03-23 | 2019-03-23 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-nac-dpca_5-15-41-22-r0_NAC_CN_WAVE2.tar` | `001315201476353859` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/NAC_DPCA/ovip-int-firmware-nac-dpca/PSA_ovip-int-firmware-nac-dpca_5-15-41-22-r0_NAC_CN_WAVE2.tar) | 2016-03-23 | 2019-03-23 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-rcc-dpca_5-15-41-22-r0_RCC_CN_WAVE2.tar` | `001315211476354598` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/RCC_DPCA/ovip-int-firmware-rcc-dpca/PSA_ovip-int-firmware-rcc-dpca_5-15-41-22-r0_RCC_CN_WAVE2.tar) | 2023-03-13 | 2026-03-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-nac-dpca_5-15-36-42-r0_NAC_CN_WAVE2.tar` | `001315201473674898` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/NAC_DPCA/ovip-int-firmware-nac-dpca/PSA_ovip-int-firmware-nac-dpca_5-15-36-42-r0_NAC_CN_WAVE2.tar) | 2016-03-23 | 2019-03-23 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-rcc-dpca_5-15-36-42-r0_RCC_CN_WAVE2.tar` | `001315211473674953` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/RCC_DPCA/ovip-int-firmware-rcc-dpca/PSA_ovip-int-firmware-rcc-dpca_5-15-36-42-r0_RCC_CN_WAVE2.tar) | 2016-04-19 | 2019-04-19 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-nac-dpca_5-15-34-12-r0_NAC_CN_WAVE2.tar` | `001315201472051120` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/NAC_DPCA/ovip-int-firmware-nac-dpca/PSA_ovip-int-firmware-nac-dpca_5-15-34-12-r0_NAC_CN_WAVE2.tar) | 2016-03-23 | 2019-03-23 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-rcc-dpca_5-15-34-12-r0_RCC_CN_WAVE2.tar` | `001315211472051177` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/RCC_DPCA/ovip-int-firmware-rcc-dpca/PSA_ovip-int-firmware-rcc-dpca_5-15-34-12-r0_RCC_CN_WAVE2.tar) | 2016-04-19 | 2019-04-19 | ❌ | certificate expired |

### WAVE3_CN

| Archive | Update ID | Download | Signature valid from | Valid to | Valid? | Reason |
| - | - | - | - | - | - | - |
| `PSA_ovip-int-firmware-rcc-dpca_41-03-05-22_RCC-r0_RCC_CN_WAVE3.tar` | `001315211606985938` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/RCC_DPCA/ovip-int-firmware-rcc-dpca/PSA_ovip-int-firmware-rcc-dpca_41-03-05-22_RCC-r0_RCC_CN_WAVE3.tar) | 2023-03-13 | 2026-03-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-nac-capsa_41-03-05-22_NAC-r0_NAC_CN_WAVE4.tar` | `001315221607000872` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/NAC_CAPSA/ovip-int-firmware-nac-capsa/PSA_ovip-int-firmware-nac-capsa_41-03-05-22_NAC-r0_NAC_CN_WAVE4.tar) | 2023-03-13 | 2026-03-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-rcc-capsa_41-03-05-22_RCC-r0_RCC_CN_WAVE3.tar` | `001315231606984694` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/RCC_CAPSA/ovip-int-firmware-rcc-capsa/PSA_ovip-int-firmware-rcc-capsa_41-03-05-22_RCC-r0_RCC_CN_WAVE3.tar) | 2019-03-13 | 2022-03-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-rcc-dpca_41-02-65-42_RCC-r0_RCC_CN_WAVE3.tar` | `001315211580716193` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/RCC_DPCA/ovip-int-firmware-rcc-dpca/PSA_ovip-int-firmware-rcc-dpca_41-02-65-42_RCC-r0_RCC_CN_WAVE3.tar) | 2019-03-13 | 2022-03-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-nac-capsa_31-08-46-42_NAC-r0_NAC_CN_WAVE3.tar` | `001315221542809160` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/NAC_CAPSA/ovip-int-firmware-nac-capsa/PSA_ovip-int-firmware-nac-capsa_31-08-46-42_NAC-r0_NAC_CN_WAVE3.tar) | 2019-03-13 | 2022-03-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-nac-dpca_31-08-69-52_NAC-r0_NAC_CN_WAVE3.tar` | `001315201551300264` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/NAC_DPCA/ovip-int-firmware-nac-dpca/PSA_ovip-int-firmware-nac-dpca_31-08-69-52_NAC-r0_NAC_CN_WAVE3.tar) | 2019-03-13 | 2022-03-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-rcc-dpca_31-08-68-22_RCC-r0_RCC_CN_WAVE3.tar` | `001315211550757923` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/RCC_DPCA/ovip-int-firmware-rcc-dpca/PSA_ovip-int-firmware-rcc-dpca_31-08-68-22_RCC-r0_RCC_CN_WAVE3.tar) | 2019-03-13 | 2022-03-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-rcc-dpca_31-08-46-42_RCC-r0_RCC_CN_WAVE3.tar` | `001315211542792657` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/RCC_DPCA/ovip-int-firmware-rcc-dpca/PSA_ovip-int-firmware-rcc-dpca_31-08-46-42_RCC-r0_RCC_CN_WAVE3.tar) | 2016-04-19 | 2019-04-19 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-rcc-capsa_31-08-46-42_RCC-r0_RCC_CN_WAVE3.tar` | `001315231542794254` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/RCC_CAPSA/ovip-int-firmware-rcc-capsa/PSA_ovip-int-firmware-rcc-capsa_31-08-46-42_RCC-r0_RCC_CN_WAVE3.tar) | 2019-03-13 | 2022-03-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-nac-capsa_31-08-25-32_NAC-r0_NAC_CN_WAVE3.tar` | `001315221530794130` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/NAC_CAPSA/ovip-int-firmware-nac-capsa/PSA_ovip-int-firmware-nac-capsa_31-08-25-32_NAC-r0_NAC_CN_WAVE3.tar) | 2016-04-19 | 2019-04-19 | ❌ | certificate expired |

### WAVE4_CN

| Archive | Update ID | Download | Signature valid from | Valid to | Valid? | Reason |
| - | - | - | - | - | - | - |
| `PSA_ovip-int-firmware-nac-dpca_41-03-05-22_NAC-r0_NAC_CN_WAVE4.tar` | `001315201607003753` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/NAC_DPCA/ovip-int-firmware-nac-dpca/PSA_ovip-int-firmware-nac-dpca_41-03-05-22_NAC-r0_NAC_CN_WAVE4.tar) | 2023-03-13 | 2026-03-13 | ❌ | certificate expired |
| `PSA_ovip-int-firmware-nac-dpca_41-02-65-42_NAC-r0_NAC_CN_WAVE4.tar` | `001315201580461805` | [PSA CN](https://majestic-web.mpsa.cn/nas/cn/mjb00/NAC_DPCA/ovip-int-firmware-nac-dpca/PSA_ovip-int-firmware-nac-dpca_41-02-65-42_NAC-r0_NAC_CN_WAVE4.tar) | 2019-03-13 | 2022-03-13 | ❌ | certificate expired |

## Firmware keys

Each key decrypts the S/MIME blobs of one release.

| Key | Update ID |
| - | - |
| `Firmware_Keys/AIO_WAVE1/65.05.24-42.key` | `001317651497874372` |
| `Firmware_Keys/AIO_WAVE1/65.06.41-22.key` | `001317651507891983` |
| `Firmware_Keys/AIO_WAVE1/65.07.68-22.key` | `001317651519295903` |
| `Firmware_Keys/AIO_WAVE1/67.01.62-52.key` | `001317651547281646` |
| `Firmware_Keys/AIO_WAVE1/67.02.23-52.key` | `001317651560332812` |
| `Firmware_Keys/NAC_CN_WAVE2/22.05.69-42-r0.key` | `001315201488808311`, `001315221488808368` |
| `Firmware_Keys/NAC_CN_WAVE2/22.06.17-42-r0.key` | `001315201493819299`, `001315221493819552` |
| `Firmware_Keys/NAC_CN_WAVE2/22.07.26-32-r0.key` | `001315201532337883`, `001315221532339711` |
| `Firmware_Keys/NAC_CN_WAVE2/22.07.88-42-r0.key` | `001315201563355623`, `001315221563352870` |
| `Firmware_Keys/NAC_CN_WAVE2/5.15.34-12-r0.key` | `001315201472051120` |
| `Firmware_Keys/NAC_CN_WAVE2/5.15.36-42-r0.key` | `001315201473674898` |
| `Firmware_Keys/NAC_CN_WAVE2/5.15.41-22-r0.key` | `001315201476353859` |
| `Firmware_Keys/NAC_CN_WAVE3/31.08.69-52-r0.key` | `001315201551300264` |
| `Firmware_Keys/NAC_CN_WAVE4/41.02.65-42-r0.key` | `001315201580461805`, `001315221580464657` |
| `Firmware_Keys/NAC_CN_WAVE4/41.03.05-22-r0.key` | `001315201607003753`, `001315221607000872` |
| `Firmware_Keys/RCC_CN_WAVE2/21.07.27-42-r0.key` | — |
| `Firmware_Keys/RCC_CN_WAVE2/21.07.88-52-r0.key` | — |
| `Firmware_Keys/RCC_CN_WAVE3/41.03.05-22-r0.key` | `001315201607003753`, `001315221607000872` |
| `Firmware_Keys/WAVE1/7.3.1-r1.key` | `001315031475762081` |
| `Firmware_Keys/WAVE2/21.04.62-52-r0.key` | `001315031484654076` |
| `Firmware_Keys/WAVE2/21.04.62-54-r0.key` | `001315031486085746` |
| `Firmware_Keys/WAVE2/21.05.65-32-r0.key` | `001315031486100876` |
| `Firmware_Keys/WAVE2/21.05.68-24-r0.key` | `001315031487843893` |
| `Firmware_Keys/WAVE2/21.05.78-22-r0.key` | `001315031493884410` |
| `Firmware_Keys/WAVE2/21.05.82-12-r0.key` | `001315031496131446` |
| `Firmware_Keys/WAVE2/21.05.90-42-r0.key` | `001315031501234256` |
| `Firmware_Keys/WAVE2/21.05.90-42-r1.key` | `001315031501521229` |
| `Firmware_Keys/WAVE2/21.06.47-34-r0.key` | `001315031511946541` |
| `Firmware_Keys/WAVE2/21.07.16-32-r0.key` | `001315031524207679` |
| `Firmware_Keys/WAVE2/21.07.67-32-r1.key` | `001315031560945905` |
| `Firmware_Keys/WAVE2/21.08.22-32-r1.key` | `001315031563976162` |
| `Firmware_Keys/WAVE2/21.08.24-12-r1.key` | `001315031576311163` |
| `Firmware_Keys/WAVE2/21.08.25-12-r0.key` | `001315031579159852` |
| `Firmware_Keys/WAVE2/21.08.84-12-r0.key` | `001315031601451350` |
| `Firmware_Keys/WAVE2/21.08.87-32-r1.key` | `001315031613548831` |
| `Firmware_Keys/WAVE2/21.08.90-52-r0.key` | `001315031666020829` |
| `Firmware_Keys/WAVE2/5.15.45-32-r0.key` | `001315031478773077` |
| `Firmware_Keys/WAVE3/31.08.05-46-r0.key` | — |
| `Firmware_Keys/WAVE3/31.09.46-62-r0.key` | `001315031542612351` |
| `Firmware_Keys/WAVE3/42.01.72-32-r0.key` | `001315031584973470` |
| `Firmware_Keys/WAVE4/42.01.72-32-r0.key` | `001315031584967617` |
| `Firmware_Keys/WAVE4/42.03.31-32-r0.key` | `001315031596556696` |
| `Firmware_Keys/WAVE4/42.03.33-42-r0.key` | `001315031622725679` |
| `Firmware_Keys/WAVE4/44.02.13-12-r0.key` | `001315031648540638` |
| `Firmware_Keys/WAVE4/44.02.16-52-r0.key` | `001315031650642080` |
| `Firmware_Keys/WAVE4/44.06.44-22-r0.key` | `001315031671116172` |
| `Firmware_Keys/WAVE4/44.07.05-22-r0.key` | `001315031675246547` |
| `Firmware_Keys/WAVE4/44.07.33-32-r0.key` | `001315031692686757` |

