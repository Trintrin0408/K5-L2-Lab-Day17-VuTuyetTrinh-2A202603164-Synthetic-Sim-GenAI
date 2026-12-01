# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời xám nhưng cảnh vẫn sáng đều, không thấy hạt mưa, mặt đường chỉ hơi bóng, không có vũng nước hay phản chiếu đèn, nên chưa đạt "đêm mưa" của S-01. Xe buýt nằm ngang đường cách khoảng 10 m, một người đi bộ băng qua trước đầu xe buýt, đúng kịch bản. Không thấy xe con phía trước, đường trống, không có xe hay người khác, trái với mật độ 40 xe, 20 người. Người được chiếu sáng phẳng, không có bóng, trông giả.
- Nhận xét nhãn: Box bus #1 (vis 0.99) và person #3 (vis 1.00) sát vật, mask khớp, giữ cả hai. Có khoảng 10 xe con bị che hoàn toàn (bbox null, vis 0), nên lọc khỏi tập train. Không thấy vật nào bị thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mưa từ 42 lên khoảng 80 và độ ướt mặt đường lên khoảng 80 để thấy mưa và phản chiếu. Hạ mặt trời xuống khoảng −20° và bật đèn xe, đèn đường để ra đêm thật. Đặt xe con dẫn đường lệch làn để không bị xe buýt che hết, và kiểm tra lại việc spawn xe và người vì đường đang trống.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Chập tối, đúng thời điểm S-01. Không thấy hạt mưa, mặt đường chỉ hơi ướt, chưa ra "đêm mưa". Xe buýt nằm ngang đường, đầu xe hướng sang phải, cách khoảng 10 m, đúng kịch bản. Một người đi bộ đứng trước xe buýt, thấy rõ toàn thân. Không có xe con phía trước, cũng không có xe hay người nào khác, đường vắng, trái với mật độ 40 xe, 20 người. Lỗi trông giả: cây xuyên qua thân xe buýt (va chạm mô hình), người không có bóng đổ.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.94) và person #3 (vis 1.00) sát vật, giữ cả hai. Bus vis 0.94 do một phần thân bị người và cây che, vẫn đủ để train. 30 xe con và 10 người khác bị che hoàn toàn (bbox null, vis 0), cần lọc khỏi tập train. Không thấy vật nào bị thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mưa từ 42 lên khoảng 80 và độ ướt mặt đường lên khoảng 80 để thấy rõ mưa. Kiểm tra va chạm khi đặt xe buýt: dời xe ra khỏi vị trí có cây hoặc dùng điểm spawn không có vật cản. Bật đổ bóng cho người đi bộ. Đưa xe con và người đi bộ khác vào tầm nhìn camera, vì hiện tất cả đều nằm sau xe buýt.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Chập tối, đúng thời điểm S-01. Không có mưa, mặt đường chỉ hơi ướt. Xe buýt nằm ngang đường cách khoảng 10 m, bố cục gần như trùng ảnh 02, chỉ khác người đi bộ đi theo hướng ngược lại; cảnh lặp lại nên ít giá trị đa dạng. Người đứng trước xe buýt, thấy rõ toàn thân. Không có xe con phía trước, không có xe hay người nào khác. Chỗ trông giả: người không có bóng đổ, ánh đèn chiếu phẳng, không giống đèn đường ban đêm.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.99) và person #3 (vis 1.00) sát vật, giữ cả hai. 5 xe con bị che hoàn toàn (bbox null, vis 0), cần lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mưa lên khoảng 80 và độ ướt mặt đường lên khoảng 80. Thay đổi vị trí và hướng xe buýt, khoảng cách (ví dụ 8–15 m) giữa các frame để tránh trùng cảnh với ảnh 02. Thêm nguồn sáng thật (đèn đường, đèn pha xe) và bật bóng đổ cho người đi bộ.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Trời tối, có đèn đường, đúng thời điểm S-01. Không thấy hạt mưa, mặt đường chỉ hơi ướt. Đuôi xe buýt chồm lên vỉa hè cạnh cây, vị trí không hợp lý. Người đi bộ đứng trên vỉa hè cạnh xe buýt chứ không băng qua đường, nên chưa đúng tình huống "người băng qua trước xe buýt". Có một xe con màu đỏ ở xa bên phải, nhưng không phải xe con đi phía trước như kịch bản. Ngoài ra đường vẫn vắng, không có người khác. Người đi bộ không có bóng đổ.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.93, một phần đuôi bị cây che), person #3 (vis 1.00) và car #16 (vis 1.00) đều sát vật. Box car #16 dẹt (129×39 px) vì xe thấp và ở xa, vẫn bao trọn xe, giữ được. 23 xe con và 11 người bị che hoàn toàn (bbox null), cần lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Thêm kiểm tra vị trí spawn để xe buýt nằm hoàn toàn trên lòng đường, không đè lên vỉa hè. Đặt người đi bộ trên lòng đường, đi ngang trước đầu xe buýt. Tăng mưa lên khoảng 80 và độ ướt mặt đường lên khoảng 80. Bật bóng đổ cho người đi bộ. Đưa thêm xe và người vào tầm nhìn camera để đạt mật độ yêu cầu.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Trời tối, không có mưa, mặt đường chỉ hơi ướt, chưa đạt "đêm mưa". Xe buýt nằm ngang đường nhưng rất gần, dưới 10 m, chiếm gần hết nửa trên khung hình, gần hơn khoảng 10–12 m của kịch bản. Một người đi bộ trên lòng đường trước xe buýt, thấy rõ toàn thân. Sau đầu xe buýt bên phải lấp ló một xe màu đỏ, trông giống xe cứu hộ. Không có xe con đi phía trước, đường vắng.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.99) và person #3 (vis 1.00) sát vật, giữ. Car #4 chỉ còn một vệt dưới gầm xe buýt (vis 0.01, box 77×5 px), nên lọc bỏ vì gây nhiễu. Xe màu đỏ sau đầu xe buýt không có box; nếu đó là xe (cứu hộ hoặc xe tải) thì đang thiếu nhãn `car`. 7 người và 2 xe khác bị che hoàn toàn, lọc.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt trong 10–12 m như kịch bản; nếu muốn có ca xe buýt rất gần thì ghi rõ là một biến thể riêng. Tăng mưa lên khoảng 80 và độ ướt mặt đường lên khoảng 80. Đặt ngưỡng lọc tự động cho vật có visibility dưới 0.1 hoặc box cao dưới 10 px. Kiểm tra lại bộ sinh nhãn để mọi xe nhìn thấy (kể cả xe đặc biệt như xe cứu hộ) đều có nhãn.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Trời tối, không mưa, mặt đường chỉ hơi ướt. Xe buýt nằm ngang giữa ngã tư, cách khoảng 10 m, đúng kịch bản; khác các ảnh trước là bối cảnh ngã tư, có thêm đa dạng nền. Người đi bộ đi gần đầu xe buýt, thấy rõ toàn thân, nhưng vẫn là cùng một nhân vật (đồ nâu) như mọi ảnh trước. Không thấy xe con phía trước. Chỗ trông giả: ban đêm mà xe buýt tắt hết đèn, người không có bóng đổ.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.98, box có tính cả gương chiếu hậu) và person #3 (vis 1.00) sát vật, giữ cả hai. 8 xe con và 2 người bị che hoàn toàn, lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Bật đèn pha, đèn hậu cho xe buýt và các xe khác (light state) để cảnh ban đêm thật hơn. Chọn ngẫu nhiên mẫu người đi bộ (walker blueprint) khác nhau về giới tính, tuổi, trang phục, thay vì dùng một nhân vật. Bật bóng đổ cho người. Tăng mưa lên khoảng 80 và độ ướt mặt đường lên khoảng 80.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Trời tối, không thấy hạt mưa nhưng mặt đường ướt rõ hơn các ảnh trước, có vệt phản chiếu đỏ của đèn hậu xe phía sau xe buýt, gần với "đêm mưa" nhất từ đầu lô. Xe buýt nằm ngang đường cách khoảng 10 m, người đi bộ băng qua trước xe buýt, thấy rõ toàn thân, đúng kịch bản. Đây là ảnh đầu tiên có xe con phía trước: car #7 nằm sau xe buýt, chỉ thấy gầm và đèn; thêm car #12 màu xanh ở làn bên trái, bật đèn pha, bị cắt ở mép ảnh. Chỗ trông giả: xe buýt tắt hết đèn, người không có bóng, vẫn là cùng một nhân vật đồ nâu.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.99), person #3 (vis 1.00), car #12 (vis 0.94) sát vật, giữ. Car #12 bị cắt ở mép trái ảnh nhưng vis vẫn 0.94 vì visibility chỉ tính phần bị che, không tính phần ra ngoài khung hình; nên thêm cờ truncated. Car #7 (vis 0.18, box 82×18 px) giữ làm ca bị che nặng, đánh dấu occluded. 8 xe và 2 người bị che hoàn toàn, lọc.
- Cần cải thiện kịch bản: Giữ mức ướt mặt đường như ảnh này cho cả lô, và tăng mưa lên khoảng 80 để thấy hạt mưa. Bật đèn cho xe buýt. Dùng nhiều mẫu người đi bộ khác nhau và bật bóng đổ. Bổ sung trường truncated vào nhãn để phân biệt vật bị cắt mép với vật bị che.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh nằm trong hầm chui, đèn hầm sáng trắng, góc trái phía cửa hầm trông như trời còn sáng, nên không ra "đêm mưa" của S-01. Mặt đường ướt, có vũng nước phản chiếu rõ nhất từ đầu lô, nhưng vô lý vì trong hầm có mái che, không có mưa rơi. Xe buýt nằm ngang đường cách khoảng 8–10 m, đuôi xe sát cột hầm. Người đi bộ đứng trước đuôi xe gần cột, thấy rõ toàn thân, vẫn là cùng nhân vật đồ nâu. Không thấy xe con phía trước.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.99) và person #3 (vis 1.00) sát vật, giữ. Car #2 chỉ thấy 3% dưới gầm xe buýt (box 38×9 px), lọc bỏ. 13 xe và 5 người bị che hoàn toàn, lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Loại các điểm spawn nằm trong hầm hoặc có mái che khỏi kịch bản đêm mưa, hoặc tách thành một kịch bản "hầm" riêng với mặt đường khô. Nếu giữ cảnh hầm thì cần cho thấy rõ là ban đêm bên ngoài cửa hầm. Dùng nhiều mẫu người đi bộ khác nhau.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Trời tối, không mưa, mặt đường hơi ướt. Bối cảnh khu nhà cao tầng. Xe buýt không vuông góc hoàn toàn mà hơi chéo, đầu xe sát vỉa hè bên phải. Người đi bộ đi trước đầu xe buýt, thấy rõ toàn thân. Không có xe con phía trước, đường vắng. Chỗ trông giả: kính xe buýt trong suốt quá mức, nhìn xuyên thấy rõ các toà nhà phía sau; người không có bóng đổ, vẫn là cùng nhân vật đồ nâu.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.99) và person #3 (vis 1.00) sát vật, giữ. Lưu ý mask bus phủ cả vùng cửa kính, nơi thực tế nhìn thấy toà nhà phía sau; với tập segmentation cần quy ước rõ có tính kính là một phần xe hay không. 4 người và 2 xe bị che hoàn toàn, lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Giảm độ trong suốt của kính xe buýt hoặc thêm hành khách bên trong cho thật hơn. Kiểm soát góc đặt xe buýt (yaw) quanh 90° ± 15° và giữ xe cách vỉa hè tối thiểu 1 m. Tăng mưa lên khoảng 80, bật bóng đổ và dùng nhiều mẫu người khác nhau.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Trời tối, không mưa, mặt đường hơi ướt. Bối cảnh khu dân cư, đường cong, có bãi cỏ và nhà thấp tầng, khác hẳn các ảnh phố trước nên tăng đa dạng nền. Xe buýt nằm ngang, bánh trước sát lề đường. Người đi bộ đi trước phần giữa thân xe buýt, thấy rõ toàn thân. Không có xe con phía trước, đường vắng, không có xe hay người khác.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.98) và person #3 (vis 1.00) sát vật, giữ cả hai. 2 người và 1 xe bị che hoàn toàn, lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Giữ thêm các frame ở khu dân cư như ảnh này để đa dạng nền. Đưa xe con dẫn đường và người đi bộ khác vào tầm nhìn để đúng mật độ. Tăng mưa lên khoảng 80 và độ ướt mặt đường lên khoảng 80.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Trời tối, có đèn đường, không mưa. Bối cảnh đường rộng ven tường gạch, cây và bãi cỏ. Xe buýt nằm ngang đường khoảng 10–12 m, người đi bộ băng qua trước phần giữa thân xe, thấy rõ toàn thân, đúng kịch bản. Không có xe con phía trước, đường vắng, chỉ có 1 xe trong cả cảnh và xe đó bị che hoàn toàn. Người không có bóng đổ, vẫn là cùng nhân vật đồ nâu.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.99) và person #3 (vis 1.00) sát vật, giữ. 1 xe bị che hoàn toàn, lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Tăng số xe và người được spawn quanh khu vực camera (hiện chỉ có 1 xe trong cảnh, quá thấp so với 40 xe, 20 người). Tăng mưa lên khoảng 80, bật bóng đổ, đa dạng mẫu người đi bộ.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Trời tối, không mưa, mặt đường hơi ướt. Bối cảnh khu chung cư. Xe buýt rất gần, dưới 10 m, chiếm gần hết chiều ngang khung hình và đè lên vạch vàng giữa đường. Người đi bộ đứng trước bánh sau, ở phía đuôi xe, thấy rõ toàn thân. Không thấy xe con phía trước hay xe, người nào khác. Chỗ trông giả: xe buýt tắt đèn, người không có bóng, vẫn là cùng nhân vật đồ nâu.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.98) và person #3 (vis 1.00) sát vật, giữ. Có tới 21 xe và 13 người bị che hoàn toàn, nhiều nhất từ đầu lô: mật độ spawn có đạt nhưng toàn bộ nằm sau xe buýt hoặc ngoài tầm camera, nên ảnh không có giá trị về mật độ. Cần lọc các vật này. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Giữ khoảng cách xe buýt 10–12 m để không che kín khung hình. Spawn một phần xe và người ở phía camera (trước xe buýt, hai bên lề) để chúng thật sự xuất hiện trong ảnh. Bật đèn xe buýt, bóng đổ cho người và đa dạng mẫu người đi bộ.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Trời tối, có đèn đường; không thấy hạt mưa nhưng mặt đường bóng ướt hơn đa số ảnh trước. Xe buýt nằm ngang khoảng 10–12 m, đầu xe gần chạm bức tường đá bên phải. Người đi bộ băng qua trước phần giữa xe, thấy rõ toàn thân. Phía sau đuôi xe buýt bên trái lấp ló một xe con nhỏ. Chỗ trông giả: xe buýt trông như treo lơ lửng, bánh không tì xuống mặt đường; đèn rọi trên tường đá sáng chói bất thường so với cảnh đêm.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.99) và person #3 (vis 1.00) sát vật, giữ. Car #17 (vis 0.27, box 23×29 px) vẫn thấy rõ đuôi xe, vừa đủ ngưỡng 20 px, giữ làm ca bị che nặng, đánh dấu occluded. Car #2 chỉ là vệt dưới gầm xe buýt (vis 0.03, box 80×6 px), lọc bỏ. 13 xe và 11 người bị che hoàn toàn, lọc.
- Cần cải thiện kịch bản: Đặt xe buýt bằng lệnh snap xuống mặt đường (hoặc kiểm tra độ cao z khi spawn) để bánh xe chạm đất. Giữ khoảng trống tối thiểu 1–2 m giữa đầu xe buýt và tường. Giảm cường độ đèn rọi trên tường. Tăng mưa lên khoảng 80.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Trời tối, không mưa, mặt đường hơi ướt. Gần như cùng địa điểm với ảnh 04: cùng bức tường có đèn và cùng xe con màu đỏ đỗ bên phải, nhưng lần này xe buýt nằm hẳn trên lòng đường, cách khoảng 10 m. Người đi bộ băng qua trước nửa sau xe buýt, thấy rõ toàn thân, đúng kịch bản. Không có xe con đi phía trước. Chỗ trông giả: xe buýt tắt đèn, người không có bóng, vẫn là cùng nhân vật đồ nâu.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.99), person #3 (vis 1.00) và car #14 (vis 0.97) sát vật, giữ. Car #14 bị cắt ở mép phải ảnh nhưng vis vẫn 0.97, cần thêm cờ truncated. 20 xe và 10 người bị che hoàn toàn, lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Tránh lấy nhiều frame ở cùng một địa điểm (ảnh 04 và 14 trùng nền); giới hạn số frame trên mỗi điểm spawn và rải điểm spawn khắp Town03 hoặc thêm bản đồ khác. Bật đèn xe buýt, bóng đổ, đa dạng mẫu người.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Trời tối, không mưa, mặt đường hơi ướt. Cùng địa điểm bức tường đá như ảnh 13, nền lặp lại. Xe buýt nằm ngang khoảng 10 m. Người đi bộ đứng sát bánh trước, giữa đầu xe và tường, thấy rõ toàn thân. Không có xe con phía trước, đường vắng. Chỗ trông giả: bánh sau xe buýt bị lún xuống mặt đường (lỗi va chạm hoặc độ cao khi spawn), người không có bóng, vẫn là cùng nhân vật đồ nâu.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.98) và person #3 (vis 1.00) sát vật, giữ. Có 30 xe và 11 người bị che hoàn toàn, lọc; mật độ spawn có nhưng không xuất hiện trong ảnh. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Kiểm tra độ cao z khi đặt xe buýt để bánh xe nằm đúng trên mặt đường, không lún, không lơ lửng (lỗi này lặp lại ở ảnh 13). Giới hạn số frame ở địa điểm tường đá. Đưa xe và người vào tầm nhìn camera, bật bóng đổ, đa dạng mẫu người.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Trời tối, không mưa. Bối cảnh khu phố có cây, hàng rào xanh, ghế đá. Xe buýt nằm ngang khoảng 10 m, bánh trước sát vỉa hè. Người đi bộ chính đứng cạnh bánh trước, thấy rõ toàn thân. Lần đầu tiên trong lô có thêm một người khác nhân vật: một phụ nữ áo xanh đứng trên vỉa hè bên phải, tăng đa dạng người. Không có xe con phía trước. Người không có bóng đổ.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.98), person #3 (vis 1.00) và person #7 (vis 1.00) sát vật, giữ cả ba. 2 xe và 2 người bị che hoàn toàn, lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Lấy ảnh này làm hướng cho cả lô: luôn có thêm người đi bộ phụ, khác mẫu người chính, đứng hoặc đi trên vỉa hè. Thêm xe con dẫn đường phía trước. Tăng mưa lên khoảng 80, bật bóng đổ.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Trời tối, không mưa, mặt đường hơi ướt. Bối cảnh đường rộng nhiều làn, tường gạch bên phải. Xe buýt không vuông góc mà xoay chéo khoảng 20–30° so với hướng đường, cách khoảng 8–10 m, trái với yêu cầu "nằm gần như ngang đường". Người đi bộ đứng cạnh bánh sau ở đuôi xe, thấy rõ toàn thân. Không có xe con phía trước, đường vắng (chỉ 1 xe trong cảnh và bị che). Chỗ trông giả: xe buýt tắt đèn, người không có bóng, vẫn là cùng nhân vật đồ nâu.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.98) và person #3 (vis 1.00) sát vật, giữ. Box bus rộng hơn thường do xe đặt chéo, vẫn đúng phần nhìn thấy. 1 xe bị che hoàn toàn, lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Giới hạn góc xoay xe buýt trong khoảng 90° ± 15° so với hướng đường, hoặc nếu muốn giữ góc chéo thì ghi thành một biến thể riêng. Bật đèn xe buýt, thêm xe con dẫn đường, bật bóng đổ và đa dạng mẫu người.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Trời tối, không mưa, mặt đường hơi ướt. Bối cảnh khu phố có cây và hàng rào gỗ. Xe buýt rất gần, dưới 10 m, chắn hết cả 2 làn và chiếm gần hết chiều ngang ảnh. Người đi bộ băng qua trước phần giữa xe, thấy rõ toàn thân. Không có xe con phía trước. Chỗ trông giả: xe buýt tắt đèn, người không có bóng, vẫn là cùng nhân vật đồ nâu.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.99) và person #3 (vis 1.00) sát vật, giữ. 14 xe và 12 người bị che hoàn toàn sau xe buýt, lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Đưa khoảng cách xe buýt về 10–12 m để thấy được một phần đường hai bên và các xe, người phía sau. Bật đèn xe buýt, thêm xe con dẫn đường lệch làn, bật bóng đổ và đa dạng mẫu người.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Trời tối, không mưa, có một vệt đường ướt bên phải. Bối cảnh ngã tư có đèn giao thông đang đỏ, nhà gạch hai bên. Xe buýt nằm ngang chắn giữa giao lộ, khoảng 10–12 m, người đi bộ đứng trước phần giữa xe trên vạch dừng, thấy rõ toàn thân. Không có xe con nào, kể cả xe dừng chờ đèn đỏ, nên cảnh ngã tư thiếu thực tế. Chỗ trông giả: xe buýt tắt đèn và đỗ chắn giữa ngã tư vô lý; vạch kẻ đường trông lạ (vạch dừng và vạch làn đan nhau không đúng quy tắc); người không có bóng, vẫn là cùng nhân vật đồ nâu.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.99) và person #3 (vis 1.00) sát vật, giữ. Box người hẹp (27×126 px) vì người quay nghiêng, vẫn đúng. 4 xe bị che hoàn toàn, lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Ở ngã tư, cho xe buýt chạy qua giao lộ theo đèn (dùng autopilot hoặc traffic manager) thay vì đỗ chắn giữa, và spawn thêm xe dừng chờ đèn đỏ trong tầm camera. Bật đèn xe buýt, bóng đổ, đa dạng mẫu người.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Trời tối, không mưa, mặt đường hơi ướt. Cảnh nằm dưới gầm cầu cạn, khu nhà cũ; nếu có mưa thì vùng này cũng bị cầu che nên không hợp với "đêm mưa". Xe buýt nằm ngang khoảng 10 m, đầu xe sát trụ cầu. Người đi bộ đi trước đầu xe, thấy rõ toàn thân. Không có xe con phía trước, đường vắng. Chỗ trông giả: xe buýt trông lơ lửng, bánh không tì xuống mặt đường; trụ cầu như xuyên vào đầu xe.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.99) và person #3 (vis 1.00) sát vật, giữ. 9 xe và 5 người bị che hoàn toàn, lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Loại điểm spawn dưới gầm cầu khỏi kịch bản đêm mưa (giống trường hợp hầm ở ảnh 08). Kiểm tra va chạm và độ cao z khi đặt xe buýt để không xuyên trụ cầu và bánh chạm đất. Thêm xe con dẫn đường.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Trời tối, không mưa, mặt đường hơi ướt. Bối cảnh đường rộng, có cầu cạn ở phía xa. Xe buýt nằm ngang khoảng 8–10 m, người đi bộ đi ở phía đuôi xe, thấy rõ toàn thân. Có một xe con màu xanh đậm bật đèn pha, ló ra sau đuôi xe buýt và bị che khoảng một nửa. Đây là ca che khuất tốt, sát với mục đích của S-01 (xe buýt chắn tầm nhìn). Người không có bóng, vẫn là cùng nhân vật đồ nâu.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.98), person #3 (vis 1.00) và car #4 (vis 0.58) sát vật, giữ cả ba; car #4 đánh dấu occluded. Car #2 là nhãn rác (vis 0.001, box 6×2 px), lọc bỏ. 1 xe bị che hoàn toàn, lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Sinh thêm nhiều frame kiểu này: xe con hoặc người ló ra một phần sau xe buýt với visibility 0.3–0.7. Đặt ngưỡng lọc tự động cho box nhỏ hơn 10 px. Tăng mưa lên khoảng 80, bật bóng đổ, đa dạng mẫu người.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cảnh lại nằm trong hầm chui như ảnh 08, đèn huỳnh quang, không thể có mưa nên không đạt "đêm mưa". Xe buýt nằm ngang khoảng 10 m, đuôi xe khuất sau cột hầm bên trái. Người đi bộ đi trước đầu xe, thấy rõ toàn thân. Không có xe con phía trước, đường vắng. Chỗ trông giả: bánh trước xe buýt lơ lửng, không chạm đất; xe buýt tắt đèn.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.86) và person #3 (vis 1.00) sát vật, giữ. Mask bus cắt đúng tại mép cột, box chỉ bao phần nhìn thấy. 14 xe và 5 người bị che hoàn toàn, lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Loại điểm spawn trong hầm khỏi kịch bản đêm mưa (lần thứ hai gặp, sau ảnh 08). Kiểm tra độ cao z khi spawn xe buýt để bánh chạm đất. Bật đèn xe buýt.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Trời tối, cảnh nằm dưới kết cấu cầu bằng khung thép. Không thấy hạt mưa nhưng mặt đường bóng ướt, có phản chiếu. Xe buýt nằm ngang khoảng 8–10 m, đầu xe chồm lên vỉa hè cạnh nhà. Người đi bộ đi trước phần giữa xe, thấy rõ toàn thân. Không có xe con phía trước, đường vắng. Chỗ trông giả: bánh trước xe buýt lún xuống mặt đất ở chỗ vỉa hè; xe buýt tắt đèn.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.98) và person #3 (vis 1.00) sát vật, giữ. 1 xe bị che hoàn toàn, lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Kiểm tra va chạm với vỉa hè và độ cao z khi đặt xe buýt để bánh không lún hay chồm lên vỉa hè. Tránh điểm spawn dưới cầu cho kịch bản đêm mưa. Bật đèn xe buýt, thêm xe con dẫn đường.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cảnh nằm trong hầm hoặc bãi đỗ ngầm, đèn trần, không thể có mưa. Một cột bê tông lớn che khoảng một phần ba thân xe buýt. Người đi bộ đứng sát cột, chìm trong bóng tối, gần như không nhìn thấy bằng mắt. Xe buýt nằm ngang khoảng 10 m, bánh trước lơ lửng không chạm đất. Không có xe con phía trước. Đây là ca khó hiếm (người khuất trong bóng tối cạnh vật cản) nhưng không đúng bối cảnh đêm mưa ngoài đường của S-01.
- Nhận xét nhãn: Box và mask sát vật. Bus #1 vis 0.66, mask tách đúng thành hai phần hai bên cột; giữ làm ca bị che. Person #3 ghi vis 1.00 nhưng thực tế gần như không thấy vì quá tối: visibility chỉ tính phần bị che, không tính ánh sáng, nên dễ gây hiểu nhầm. Cần gắn thêm cờ "khó/thiếu sáng" hoặc kiểm tra lại trước khi đưa vào train. 1 xe bị che hoàn toàn, lọc.
- Cần cải thiện kịch bản: Loại điểm spawn trong hầm và bãi đỗ ngầm khỏi kịch bản đêm mưa (lần thứ ba gặp, sau ảnh 08 và 22); nếu muốn giữ ca người trong bóng tối thì tách thành kịch bản riêng. Kiểm tra độ cao z để bánh xe buýt chạm đất. Bổ sung chỉ số độ sáng vùng vật (ví dụ độ sáng trung bình trong box) vào nhãn.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ảnh tối nhất lô, trông giống đêm thật. Không thấy hạt mưa nhưng mặt đường có vệt phản chiếu đỏ. Bối cảnh khu dân cư gần vòng xuyến, có vạch kẻ qua đường. Xe buýt nằm ngang khoảng 10 m, người đi bộ đi trên vạch qua đường trước đầu xe buýt. Một xe con màu đỏ bật đèn pha ló ra sau đầu xe buýt, bị che khoảng một nửa. Đây là ảnh gần với kịch bản S-01 nhất trong lô, chỉ còn thiếu mưa.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.99), person #3 (vis 1.00) và car #6 (vis 0.46) sát vật, giữ cả ba; car #6 đánh dấu occluded. Car #2 là nhãn rác (vis 0.002, box 3×3 px), lọc bỏ. 12 xe và 1 người bị che hoàn toàn, lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Dùng ảnh này làm chuẩn cho cả lô về độ tối (mặt trời thấp hơn khoảng −15° đến −20°), bối cảnh có vạch qua đường và xe con bị che một phần. Chỉ cần thêm mưa khoảng 80 để thấy hạt mưa. Bật đèn xe buýt.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Trời tối, không mưa, mặt đường bóng ướt. Cùng địa điểm dưới khung thép như ảnh 23, nền lặp lại. Xe buýt nằm ngang khoảng 8–10 m, người đi bộ đi trước phần giữa xe, thấy rõ toàn thân. Đường vắng, chỉ có một xe con rất xa ở cuối đường. Chỗ trông giả: xe buýt lơ lửng, bánh không chạm đất; xe buýt tắt đèn.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.99) và person #3 (vis 1.00) sát vật, giữ. Car #4 ở rất xa (box 9×4 px, vis 1.00), dưới ngưỡng 20 px, lọc bỏ. 3 người và 1 xe bị che hoàn toàn, lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Giới hạn số frame tại địa điểm khung thép (đã gặp ở ảnh 23). Kiểm tra độ cao z để bánh xe buýt chạm đất. Bật đèn xe buýt và đưa thêm xe vào gần camera thay vì chỉ có xe ở rất xa.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Trời rất tối, mặt đường ướt có phản chiếu đèn. Bối cảnh đường hẹp giữa tường nhà bên trái và tường đá bên phải. Xe buýt nằm ngang khoảng 10 m nhưng đuôi xe xuyên thẳng vào tường bên trái (lỗi va chạm khi spawn), vị trí không thể có ngoài đời. Người đi bộ đứng sát tường ở phía đuôi xe, chìm trong bóng tối, rất khó thấy. Không có xe con phía trước.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.80, phần đuôi bị tường che) và person #3 (vis 1.00) sát vật. Bus vis 0.80 thực chất do xe cắm vào tường chứ không phải bị che hợp lý, nên lọc cả ảnh khỏi tập train hoặc đánh dấu lỗi. Person ghi vis 1.00 nhưng gần như không nhìn thấy vì tối, giống ảnh 24. 6 xe và 6 người bị che hoàn toàn, lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Bắt buộc kiểm tra va chạm (bounding box của xe buýt không giao với tường, nhà) trước khi chụp frame; loại các điểm spawn ở đường hẹp không đủ chỗ cho xe buýt nằm ngang. Bổ sung chỉ số độ sáng vùng vật để phát hiện người bị chìm trong bóng tối.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Trời tối, không mưa, mặt đường hơi ướt. Bối cảnh khu chung cư. Xe buýt nằm ngang khoảng 8–10 m, người đi bộ chính đứng ở đầu xe, thấy rõ toàn thân. Có thêm một người đàn ông áo kẻ caro, khác nhân vật chính, đứng trên vỉa hè bên phải; đây là ảnh thứ hai trong lô có người phụ (sau ảnh 16). Không có xe con phía trước. Người không có bóng đổ.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.98), person #3 (vis 1.00) và person #29 (vis 1.00, box 40×92 px) sát vật, giữ cả ba. 22 xe và 13 người bị che hoàn toàn, lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Tăng tỉ lệ frame có người phụ như ảnh này và ảnh 16 (hiện chỉ 2/30). Thêm xe con dẫn đường phía trước. Tăng mưa lên khoảng 80, bật bóng đổ.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Trời tối, không mưa, mặt đường gần như khô. Bối cảnh ngã tư có đèn giao thông. Xe buýt nằm ngang giữa giao lộ khoảng 10–12 m, người đi bộ băng qua trước nửa sau xe, thấy rõ toàn thân. Đây là ảnh hiếm hoi trong lô thấy rõ bóng đổ của người trên mặt đường, trông thật hơn. Không có xe con phía trước, đường vắng. Chỗ trông giả: bánh trước xe buýt lơ lửng, không chạm đất.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.98) và person #3 (vis 1.00) sát vật, giữ. 8 xe và 2 người bị che hoàn toàn, lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Bật bóng đổ như ảnh này cho toàn bộ lô. Kiểm tra độ cao z để bánh xe buýt chạm đất. Spawn xe dừng chờ đèn ở ngã tư trong tầm camera. Tăng mưa lên khoảng 80 và độ ướt mặt đường.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Trời tối, không mưa, mặt đường hơi ướt. Lần thứ ba gặp địa điểm bức tường đá (sau ảnh 13 và 15), đèn rọi trên tường vẫn sáng chói. Xe buýt nằm ngang khoảng 10–12 m, đầu xe sát tường. Người đi bộ đi trước đầu xe, thấy rõ toàn thân. Không có xe con phía trước, đường vắng.
- Nhận xét nhãn: Box và mask bus #1 (vis 0.98) và person #3 (vis 1.00) sát vật, giữ. Car #2 chỉ là vệt dưới gầm xe buýt (vis 0.09, box 81×11 px), lọc bỏ. 25 xe và 9 người bị che hoàn toàn, lọc. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Giới hạn tối đa 1–2 frame cho mỗi địa điểm; địa điểm tường đá đã chiếm 3/30 ảnh. Giữ khoảng trống 1–2 m giữa đầu xe buýt và tường, giảm cường độ đèn rọi. Tăng mưa lên khoảng 80.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Không ra "đêm mưa".** Cả 30/30 ảnh không thấy hạt mưa. Đa số mặt đường chỉ hơi ướt; chỉ vài ảnh có vũng nước hoặc phản chiếu (07, 08, 13, 25, 27), và một trong số đó lại nằm trong hầm (08) nên vô lý. Có 6 ảnh nằm trong hầm, bãi đỗ ngầm hoặc dưới cầu (08, 20, 22, 23, 24, 26), nơi mưa không thể rơi. Nhiều ảnh còn sáng đều như đèn studio, chưa ra chập tối hay đêm thật; chỉ ảnh 25 trông giống đêm thật.
  2. **Lỗi đặt xe buýt (va chạm và độ cao).** Xe buýt lơ lửng hoặc lún bánh ở ít nhất 8 ảnh (13, 15, 20, 22, 23, 24, 26, 29). Xe xuyên qua vật thể ở 3 ảnh: cây (02), trụ cầu (20), tường (27). Xe chồm lên vỉa hè ở 2 ảnh (04, 23). Ngoài ra xe đỗ chắn giữa ngã tư (19), xoay chéo khoảng 20–30° (17), hoặc quá gần, dưới 10 m, chắn kín khung hình (05, 12, 18). Xe buýt luôn tắt đèn dù là ban đêm.
  3. **Thiếu đa dạng và mật độ.** Người đi bộ chính luôn là cùng một nhân vật mặc đồ nâu; chỉ 2/30 ảnh có thêm người khác (16, 28). Người hầu như không có bóng đổ (chỉ ảnh 29 có). JSON cho thấy mỗi ảnh có hàng chục xe và người được spawn (tới 30 xe ở ảnh 15, 34 vật ở ảnh 12), nhưng gần như tất cả nằm sau xe buýt với bbox null; đường trong ảnh luôn vắng. Xe con "phía trước" chỉ thấy ở ảnh 07. Nền cảnh lặp lại: tường đá 3 lần (13, 15, 30), tường đèn và xe đỏ (04, 14), khung thép (23, 26), hầm (08, 22), bố cục gần như trùng (02, 03).
- Tình huống còn thiếu:
  - **Người ló ra một phần từ sau xe buýt.** Kịch bản yêu cầu "một số frame có người khuất sau xe buýt", nhưng mọi người nhìn thấy trong 30 ảnh đều có vis 1.00; không có ảnh nào có người bị che 30–70%. Đây là ca nguy hiểm nhất mà S-01 nhắm tới.
  - Trẻ em, người cao tuổi, người cầm ô hoặc mặc áo mưa, người đi theo nhóm.
  - Mưa thật: hạt mưa, vũng nước, phản chiếu đèn pha và đèn đường, kính camera đọng nước.
  - Xe con dẫn đường nhìn rõ và xe cộ đông đúc trong khung hình; xe buýt đang chạy, bật đèn.
  - Xe con bị che một phần (visibility 0.3–0.7) mới có 3 ảnh (07, 21, 25), quá ít.
  - Góc camera và khoảng cách khác nhau; xe buýt ở nhiều vị trí trong khung hình thay vì luôn nằm giữa.
- Đề xuất kịch bản cho lần chạy sau:
  - **Thời tiết:** mưa 80–90, độ ướt mặt đường (wetness) 80, vũng nước (puddles) 50, mặt trời −15° đến −20°. Bật đèn pha và đèn hậu cho mọi xe, kể cả xe buýt.
  - **Điểm spawn:** chỉ lấy điểm ngoài trời, loại hầm, bãi đỗ ngầm, gầm cầu và đường hẹp. Mỗi địa điểm tối đa 1–2 frame. Thêm bản đồ (Town05, Town10HD) hoặc nhiều seed khác nhau để đa dạng nền.
  - **Đặt xe buýt:** kiểm tra va chạm của bounding box với tường, cây, cột và vỉa hè trước khi chụp; snap bánh xuống mặt đường; góc xoay 90° ± 15°; khoảng cách 10–12 m.
  - **Người đi bộ:** chọn ngẫu nhiên mẫu người (nhiều giới tính, tuổi, có trẻ em); bật bóng đổ. Khoảng 30% số frame cho người đi ra từ sau đầu hoặc đuôi xe buýt với visibility 0.3–0.7. Thêm 1–3 người phụ trên vỉa hè.
  - **Mật độ:** spawn một phần xe và người ở phía camera (trước xe buýt, hai bên lề), bảo đảm có xe con dẫn đường lệch làn để không bị xe buýt che hết.
  - **Nhãn:** tự động lọc vật có visibility dưới 0.1 hoặc box dưới 20×20 px (các nhãn rác như ở ảnh 05, 08, 13, 21, 25, 26, 30); thêm cờ truncated cho vật bị cắt mép (ảnh 07, 14); thêm chỉ số độ sáng trong box để đánh dấu người chìm trong bóng tối (ảnh 24, 27); quy ước rõ mask xe buýt có tính phần kính hay không (ảnh 09).
