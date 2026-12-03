# Exam photo and signature sizes (India)

Official upload sizes for photos, signatures and other documents in Indian government and entrance exam forms.
Every row links the notice it comes from, with the date it was checked.

- `data/sizes.json`: the full data
- `data/sizes.csv`: the same data for spreadsheets

Last checked: 26 Nov 2026. Notices change every year, so always confirm with the notice of the exam you are applying for.

## The table

| Exam | Document | KB range | Official source |
|---|---|---|---|
| SSC | Signature | 10–20 | [SSC CGL 2026 notice, para 9.6](https://ssc.gov.in/api/attachment/uploads/masterData/NoticeBoards/Notice_of_adv_cgl_2026.pdf) |
| UPSC | Photo (photo.jpg) | 20–200 | [UPSC photo & signature upload instructions](https://upsconline.nic.in/caf/assets/PDF/instruction-photo-signature-upload-upsc.pdf) |
| UPSC | Signature, three signs (signature.jpg) | 20–100 | [UPSC photo & signature upload instructions](https://upsconline.nic.in/caf/assets/PDF/instruction-photo-signature-upload-upsc.pdf) |
| IBPS / SBI | Photo | 20–50 | [IBPS CRP PO/MT-XVI notification, Annexure III](https://www.ibps.in/wp-content/uploads/Detailed-Notification_CRP-PO-XVI_Final_V1_30.06.2026.pdf) |
| IBPS / SBI | Signature | 10–20 | [IBPS CRP PO/MT-XVI notification, Annexure III](https://www.ibps.in/wp-content/uploads/Detailed-Notification_CRP-PO-XVI_Final_V1_30.06.2026.pdf) |
| IBPS / SBI | Left thumb | 20–50 | [IBPS CRP PO/MT-XVI notification, Annexure III](https://www.ibps.in/wp-content/uploads/Detailed-Notification_CRP-PO-XVI_Final_V1_30.06.2026.pdf) |
| IBPS / SBI | Declaration | 50–100 | [IBPS CRP PO/MT-XVI notification, Annexure III](https://www.ibps.in/wp-content/uploads/Detailed-Notification_CRP-PO-XVI_Final_V1_30.06.2026.pdf) |
| RRB | Signature | 30–49 | [RRB CEN 01/2026 notice, para 13.4–13.5](https://rrb.indianrailways.gov.in/-/image/1780467818641detail_cen_01_2026_eng.pdf/examsDocuments) |
| NTA (NEET, JEE, CUET, UGC-NET) | Photo | 10–200 | [NEET (UG) 2026](https://cdnbbsr.s3waas.gov.in/s37bc1ec1d9c3426357e69acd5bf320061/uploads/2026/02/202602231394640855.pdf) · [JEE (Main) 2027](https://cdnbbsr.s3waas.gov.in/s3f8e59f4b2fe7c5705bf878bbd494ccdf/uploads/2026/10/202610241890224107.pdf) · [CUET (UG) 2026](https://cdnbbsr.s3waas.gov.in/s3d1a21da7bca4abff8b0b61b87597de73/uploads/2026/01/202601031633478370.pdf) · [UGC-NET Dec 2026](https://cdnbbsr.s3waas.gov.in/s301eee509ee2f68dc6014898c309e86bf/uploads/2026/10/20261016860019603.pdf) |
| NTA (NEET, JEE, CUET, UGC-NET) | Signature | 10–50 | [NEET (UG) 2026](https://cdnbbsr.s3waas.gov.in/s37bc1ec1d9c3426357e69acd5bf320061/uploads/2026/02/202602231394640855.pdf) · [JEE (Main) 2027](https://cdnbbsr.s3waas.gov.in/s3f8e59f4b2fe7c5705bf878bbd494ccdf/uploads/2026/10/202610241890224107.pdf) · [CUET (UG) 2026](https://cdnbbsr.s3waas.gov.in/s3d1a21da7bca4abff8b0b61b87597de73/uploads/2026/01/202601031633478370.pdf) · [UGC-NET Dec 2026](https://cdnbbsr.s3waas.gov.in/s301eee509ee2f68dc6014898c309e86bf/uploads/2026/10/20261016860019603.pdf) |
| NTA (NEET only) | All fingers and both thumbs | 10–200 | [NEET (UG) 2026 bulletin](https://cdnbbsr.s3waas.gov.in/s37bc1ec1d9c3426357e69acd5bf320061/uploads/2026/02/202602231394640855.pdf) |
| Indian passport | Photo | 20–250 (no official limit) | [ICAO photo guidelines, Embassy of India, Manila](https://eoimanila.gov.in//docs/Guidelines_for_ICAO_Compliant_Photographs_for_Passport_Applications.pdf) |

## Notes

- **SSC:** the photo is no longer uploaded. The form captures a live photo with the camera; only the signature is uploaded.
- **RRB:** the source is CEN 01/2026. The same signature rule is used in other recent RRB notices (NTPC, Group D), but those were not re-read for this dataset.
- **Indian passport:** there is no official KB limit; the range shown is a practical one.
- **1 KB:** portals differ on whether 1 KB is 1,000 or 1,024 bytes. Stay a little inside the range to be safe.
- `tool_preset_px` and `tool_preset_dpi` are the pixel presets used by the [Zhatpat Tools exam photo maker](https://zhatpattools.com/exam-photo/). They are not always stated in the notice; the KB range and the source are.

## Found a change?

Open an issue with the link to the new notice and the paragraph number.

## Licence and credit

[CC BY 4.0](LICENSE). You can reuse this data anywhere, including commercially, if you credit:

> Zhatpat Tools, "Exam photo and signature sizes (India)", https://zhatpattools.com/exam-photo/#preset-sizes

Maintained by Vivek Pandey, Mumbai ([Zhatpat Tools](https://zhatpattools.com/)).
