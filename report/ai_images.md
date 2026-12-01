# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`) chạy bằng thư viện `diffusers` trên Google Colab (GPU T4), ảnh 768×432. Mỗi ảnh dùng một seed cố định để tái lập được; prompt, negative prompt và seed của từng ảnh được lưu trong `ai_images/prompts_log.json` (lần 1) và `ai_images/prompts_log_v2.json` (lần 2). Nhãn: dùng `scripts/label_ai.py`, box ban đầu sinh tự động rồi rà lại từng ảnh, sửa, thêm box và bật `occluded`/`truncated` bằng tay (168 box cuối cùng: 108 giữ từ bản tự động, 60 box thêm hoặc sửa tay).

- Prompt (ghi các prompt đã dùng):

  **Lần 1** (seed 1000–1007, 8 ảnh mỗi nhóm), dùng prompt gợi ý trong `SCENARIO.md`, thêm `realistic`:

  | Nhóm | Prompt |
  |---|---|
  | G1 | `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus, realistic` |
  | G2 | `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections, realistic` |
  | G3 | `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime, realistic` |
  | G4 | `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside, realistic` |
  | G5 | `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians, realistic` |

  Negative: `cartoon, illustration, painting, deformed, distorted, extra limbs, blurry, text, watermark, aerial view, top-down`

  **Lần 2** (seed 2000–2009, 10 ảnh mỗi nhóm G1–G4). Đổi "dashcam photo" thành "photo from car windshield" để ép góc nhìn từ trong xe, mô tả hành động cụ thể hơn, và đổi G4 từ sương mù sang ngược sáng vì ảnh sương mù lần 1 hầu như không có người:

  | Nhóm | Prompt |
  |---|---|
  | G1 | `photo from car windshield, a small child running out from behind a large parked bus into the road, Vietnamese residential street, the child partly hidden by the bus, daytime, realistic` |
  | G2 | `photo from car windshield at night, a pedestrian with umbrella walking across the zebra crossing in front of the car, heavy rain, Hanoi street, wet road reflections, headlights, realistic` |
  | G3 | `photo from car windshield, narrow Vietnamese alley, several cars parked along both sides, people walking, daytime, realistic` |
  | G4 | `photo from car windshield, Vietnamese road with strong sun glare backlight at sunset, a bus and cars ahead, a person standing on the roadside, realistic` |

  Negative lần 2 thêm `bad anatomy, empty street` (tránh người biến dạng và đường trống).

- Số ảnh sinh ra: 80 (lần 1: 40, lần 2: 40)            Số ảnh giữ lại: 29 (loại 51)

  | Nhóm | Giữ | Ảnh |
  |---|---:|---|
  | G1 trẻ em sau xe buýt | 6 | g1_12, 13, 15, 16, 17, 18 (lần 2) |
  | G2 đêm mưa, người qua đường | 6 | g2_12, 13, 16, 17, 18, 19 (lần 2) |
  | G3 ngõ hẹp ban ngày | 6 | g3_03 (lần 1); g3_12, 14, 15, 17, 20 (lần 2) |
  | G4 sương mù / ngược sáng | 6 | g4_02, 04, 08 sương mù (lần 1); g4_13, 15, 17 ngược sáng (lần 2) |
  | G5 giờ tan tầm | 5 | g5_02, 04, 05, 06, 08 (lần 1) |

  Nhãn: 168 box gồm 82 `person`, 65 `car`, 21 `bus`; 29 box bật `occluded`, 25 box bị cắt mép (`truncated`). Người đang lái xe máy được gán `person`; xe máy, xe đạp không gán.

- Lỗi thường gặp ở ảnh AI:
  - **Sai góc nhìn:** dù prompt ghi "dashcam" hay "from car windshield", nhiều ảnh trông như chụp từ vỉa hè hoặc chụp ngang thân xe (cả nhóm G1), có ảnh nhìn từ trên cao (g5_04, g5_06). Không ảnh nào thấy nắp capô hay khung kính xe.
  - **Xe buýt không giống xe buýt Việt Nam:** model hay vẽ xe van, xe buýt kiểu cổ hoặc kiểu Ấn Độ, Thái Lan (g1_12, g1_15, g1_16, g4_02). Ranh giới giữa xe van, xe buýt nhỏ và xe tải không rõ, gây khó cho việc gán lớp `bus` hay `car`.
  - **Bối cảnh "Việt Nam" chung chung:** phố, nhà và biển hiệu trông giống Đông Nam Á hoặc Nam Á nói chung; biển hiệu và biển số là chữ vô nghĩa (g1_13, g2_19, g5_02, g5_05).
  - **Bỏ qua một phần prompt:** G4 sương mù gần như không có người dù prompt ghi "person on roadside" (g4_02, g4_08 chỉ có một xe); trong G1 trẻ em hầu như không bị xe buýt che như yêu cầu "partly hidden".
  - **Chi tiết nhỏ hỏng:** người ở xa và người lái xe máy ở G5 bị méo, dính vào xe; đèn xe trong ảnh đêm mưa nhòe thành vệt sáng, khó biết có bao nhiêu xe (g2_12, g2_16); vật ở rìa ảnh bị cắt.
  - **Khó gán nhãn chính xác:** vì ảnh không có nhãn gốc, box phải vẽ tay hoặc sửa từ bản tự động; với cảnh đông (G5) dễ sót người nhỏ và khó xác định vật nào che vật nào.

- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn:**
    - Thời tiết và ánh sáng thật hơn hẳn: G2 có mưa rơi rõ, mặt đường ướt phản chiếu đèn, người cầm ô. Đây chính là thứ cả 30 ảnh CARLA thiếu.
    - Đa dạng hơn nhiều: mỗi ảnh một bối cảnh, người khác nhau (trẻ em, người già đội nón lá, người lái xe máy), trong khi CARLA lặp một nhân vật đồ nâu và vài địa điểm.
    - Đúng bối cảnh giao thông Việt Nam hơn: ngõ hẹp, xe máy đông, giờ tan tầm, có trẻ em; CARLA Town03 là phố kiểu Mỹ và đường luôn vắng.
    - Có những tình huống CARLA chưa sinh được: trẻ em chạy ra từ sau xe buýt (G1), ngược sáng lúc hoàng hôn (G4), đám đông người và xe (G5).
  - **Kém:**
    - Không có nhãn tự động chính xác: CARLA cho sẵn box, mask instance, mask semantic và visibility tính từ mô phỏng; ảnh AI phải gán tay nên tốn công, dễ sót và không có mask hay visibility.
    - Không điều khiển được tham số: không đặt chính xác khoảng cách xe buýt 10–12 m, góc camera, độ cao camera, mức mưa hay vị trí người như kịch bản CARLA; muốn tình huống cụ thể phải thử nhiều prompt và seed, tỉ lệ ảnh dùng được thấp (29/80).
    - Góc nhìn không nhất quán và không giống camera trên xe; CARLA luôn đúng camera gắn trên xe (cao 1,6 m, FOV 90°).
    - Không có chuỗi khung hình liên tiếp, không có depth hay LiDAR; vật thể có thể sai về hình học (xe biến dạng, chữ vô nghĩa), rủi ro mô hình học theo chi tiết giả.
    - Vấn đề giấy phép và nguồn gốc: phải tuân thủ giấy phép CreativeML OpenRAIL-M và ghi rõ là ảnh sinh.
  - **Kết luận:** dùng ảnh AI để bù đa dạng bối cảnh, thời tiết và ca hiếm theo kiểu Việt Nam; dùng CARLA cho dữ liệu có nhãn chính xác và kiểm soát được tham số. Nên kết hợp hai nguồn, và với ảnh AI cần rà nhãn tay kỹ.
