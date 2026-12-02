# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời tối, đèn chiếu vào thân xe và tạo vệt sáng mờ trên mặt đường, hạt mưa khó thấy. Xe buýt trắng-xanh chắn ngang vạch vàng đôi trước tòa nhà đỏ. Một người áo nâu đang bước ngang ở phía gần camera, thấy từ đầu đến chân. Lòng đường còn lại trống, nên cảnh khớp phần xe buýt và người của S-01 nhưng chưa thấy xe con.
- Nhận xét nhãn: Mask vàng theo nóc, bánh và gương phải của xe buýt. Box người 42 × 128 px sát dáng bước và mask tách khỏi thân xe dù hai box chồng nhau. Giữ cả hai nhãn, visibility của người là 100%. Không thấy ô tô nào đủ rõ để kết luận thiếu nhãn.
- Cần cải thiện kịch bản: Giữ xe buýt ngang ở 11 m và đặt một ô tô chờ ngoài đầu xe buýt, cách camera 16–18 m. Chọn khung nhìn thấy rõ ít nhất nửa thân ô tô.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đèn vàng hắt vào tường đá bên phải và phản trên mặt đường. Tán cây bên trái che một phần kính và nóc xe buýt, bánh sau trông sát mép bó vỉa bất thường. Người áo nâu bước gần bánh trước bên phải và vẫn thấy toàn thân. Đúng phần xe buýt chắn ngang và người đi bộ của S-01, hạt mưa khó phân biệt và không thấy xe con.
- Nhận xét nhãn: Mask xe buýt chừa phần tán cây, visibility 93,8%. Viền box vàng vươn tới gương phải, còn box và mask người ôm đủ tay chân. Giữ hai nhãn vì phần thân lộ còn nhận ra rõ và box không nới qua mép xe bị che.
- Cần cải thiện kịch bản: Dời điểm đặt xe buýt khoảng 1 m về phía lòng đường để bánh sau tránh mép vỉa. Giữ tán cây ở mép khung để vẫn có ca che khuất một phần xe.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Phố chập tối có đèn cao hai bên. Xe buýt nằm ngang trước dãy nhà trắng, người đang bước qua vạch vàng ở gần bánh sau. Mặt đường có các mảng sáng nhòe khá đều, khó thấy mưa đang rơi. Khớp phần người băng qua trước xe buýt của S-01, giao lộ phía sau trống và chưa thấy xe con.
- Nhận xét nhãn: Mask người tách khỏi bánh sau tối của xe buýt. Box 40 × 120 px đủ cả hai chân, visibility 99,9%. Box xe buýt giữ được cả gương phía đầu xe. Giữ hai nhãn, không thấy vật thuộc ba lớp bị bỏ sót ở phần giao lộ lộ ra.
- Cần cải thiện kịch bản: Tăng mưa từ mức yêu cầu 42 lên 60 và cho một đèn đường chiếu xiên qua ngang làn để hạt mưa nổi trên nền tối khi người bước qua vạch vàng.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Trời tối, đèn tường sáng ở nhánh đường phải. Cây tiền cảnh che đuôi xe buýt, người áo nâu còn ở bên trái sát mép vỉa và ô tô đỏ hiện rõ phía xa bên phải. Bánh sau xe buýt nhìn sát mép vỉa. Có đủ ba loại vật thể của S-01, khung này bắt được pha người ở rìa đường và ít dấu hiệu mưa trực tiếp.
- Nhận xét nhãn: Mask xe buýt dừng ở thân cây, visibility 92,6%. Người cạnh vỉa có mask riêng và thấy toàn thân. Box 129 × 39 px của ô tô đỏ theo dáng xe, mask chừa phần vệt đèn trên đường. Giữ cả ba nhãn.
- Cần cải thiện kịch bản: Kéo dài quỹ đạo người từ vỉa trái vào làn khoảng 2–3 m. Lấy thêm khung khi chân đã rời bó vỉa, vẫn giữ cây che một phần đuôi xe và ô tô đỏ ở nhánh phải.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt rất lớn trong khung, gần chạm mép trái và đầu xe sát vỉa cạnh dãy bồn hoa. Người đi ngay trước hông xe gần giữa đường. Ánh đèn làm mặt đường sáng loang, không thấy hạt mưa rõ. Tình huống chính của S-01 hiện rõ, còn ô tô dưới gầm chỉ lộ một vệt khó nhận dạng.
- Nhận xét nhãn: Mask xe buýt bám thân và bánh, box người 46 × 156 px bao được dáng bước. Lọc `car #4` khỏi tập nhận diện chính vì chỉ lộ 55 pixel, box 77 × 5 px và visibility 1,2%. Giữ nhãn xe buýt và người. Mảng đỏ sau bồn hoa bên phải quá mờ để xác nhận là xe thiếu nhãn.
- Cần cải thiện kịch bản: Đặt xe buýt ở đầu xa của khoảng S-01, 12 m, rồi dịch ô tô khuất sang bên khoảng 1,5 m để lộ một góc ô tô rõ hình dạng ở đầu xe buýt.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đèn dọc tường phía trái và nền nhà mái đỏ tạo cảnh tối ở đoạn cong. Xe buýt chắn ngang theo hướng nhìn, người bước trước bánh phía phải. Trên đường có ánh sáng loang nhưng chưa rõ hạt mưa, nền phía sau xe khá vắng. Khớp phần xe buýt và người của S-01, chưa thấy ô tô.
- Nhận xét nhãn: Mask người bám tay và hai chân trước đầu xe, box 44 × 138 px vừa dáng. Mask vàng giữ cạnh nóc và các bánh, cả hai đối tượng đủ rõ để giữ. Không có dáng ô tô nhận ra được ở hai đầu xe buýt.
- Cần cải thiện kịch bản: Đặt một ô tô chờ trên phần đường cong bên trái, cách camera khoảng 18–20 m và lệch tâm làn vừa đủ để người và xe buýt vẫn là hai vật thể chính.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Tòa gạch đỏ bên phải và đèn giao lộ bên trái tạo nền chập tối. Xe buýt nằm ngang, người đang ở gần giữa làn. Một ô tô xanh đậm lộ rõ bên trái và có một mảnh xe lộ dưới gầm, đường có phản sáng đỏ nhẹ nhưng hạt mưa không rõ. Khớp tốt phần bố trí vật thể của S-01, độ rõ của mưa còn yếu.
- Nhận xét nhãn: Mask xe buýt và người tách đúng ở chỗ giao nhau. Giữ `car #12` dù box chạm mép trái, kích thước 207 × 71 px và còn thấy rõ thân xe. Lọc `car #7` khỏi tập chính vì visibility 18,3% và box cao 18 px, trên RGB chủ yếu chỉ thấy một khe dưới gầm.
- Cần cải thiện kịch bản: Đưa ô tô xanh vào khung thêm khoảng nửa thân xe bằng cách đổi vị trí chờ ở nhánh trái. Dịch xe dưới gầm sang phải khoảng 1–2 m để tạo phiên bản che khuất còn nhận dạng được.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm có cột lớn bên trái, đèn trần mạnh và vệt phản chiếu rõ trên đường. Người đang bước trước nửa trái xe buýt, cạnh vùng sáng đỏ dưới cột. Xe buýt nằm ngang đúng bố cục S-01, nhưng ở trong hầm nên ảnh chỉ cho thấy đường bóng, không chứng minh được cảnh mưa ngoài trời.
- Nhận xét nhãn: Box và mask người ôm dáng, giữ được chân dù nền tối. Mask xe buýt bám đúng cạnh thân sát cột. `car #2` chỉ lộ một mảnh 38 × 9 px, visibility 3,1%, nên lọc khỏi tập chính. Không tính quầng đỏ trên mặt đường là vật thể.
- Cần cải thiện kịch bản: Chuyển vị trí diễn cảnh ra phía ngoài miệng hầm khoảng 8–12 m. Giữ cột ở rìa khung và lấy một ảnh khi người bước vào phần đường hở có mưa.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Phố tối với dãy nhà trắng sáng gắt bên phải. Xe buýt xoay ngang và đầu xe rất sát vùng bó vỉa. Người bước qua vạch trắng cạnh bánh trước, còn nhìn rõ toàn thân. Mặt đường xám bóng và ánh đèn trên tường khá gắt, hạt mưa khó thấy. Khớp phần xe buýt/người của S-01, chưa thấy ô tô phía trước.
- Nhận xét nhãn: Mask người bám được tay và hai chân có độ tương phản thấp. Mask xe và box vàng theo được góc nghiêng từ đuôi cao đến đầu thấp. Giữ hai nhãn, chưa thấy vật khác đủ rõ để thêm nhãn.
- Cần cải thiện kịch bản: Dời đầu xe buýt ra khỏi vỉa ít nhất 0,5 m và giảm cường độ nguồn sáng chiếu vào mặt tiền bên phải khoảng 25% để thân người nổi rõ mà tường bớt cháy sáng.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Xe buýt chắn ngang một khúc cua khu nhà thấp, đầu hướng về dải cỏ bên phải. Người bước gần bánh sau, tương phản thấp vì áo nâu trùng vùng tối trên thân xe. Mặt đường có mảng sáng tối dạng khối, ít thấy dấu mưa. S-01 đạt phần người và xe buýt ngang, chưa thấy xe con.
- Nhận xét nhãn: Mask người tách được dáng và bàn chân dù sát bánh sau. Box 45 × 129 px hợp lý, visibility 100%, nên giữ. Mask xe buýt theo được hai bánh và thân, không thấy ô tô còn lộ ở sau bụng xe.
- Cần cải thiện kịch bản: Đặt lại điểm xoay của xe buýt vào phần giữa đoạn cua, chừa ít nhất 0,5 m tới bó vỉa phía dải cỏ. Lấy thêm khung người bước lệch khỏi bánh sau khoảng 1 m.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đèn đường sáng trên đoạn thẳng có tường gạch và cây lá vàng bên phải. Người đi giữa hai vạch làn ở trước xe buýt. Dưới đầu xe có một khe tối làm xe trông hơi nhấc khỏi mặt đường, còn phản sáng tập trung thành từng mảng. Khớp bố cục chính S-01, chưa thấy mưa rơi hay xe con.
- Nhận xét nhãn: Box người 38 × 115 px giữ đủ đầu và chân. Mask xe buýt sát lốp và thân, không kéo theo các đốm phản sáng trên đường. Giữ hai nhãn, khoảng tối dưới đầu xe chưa đủ để xác định thêm vật.
- Cần cải thiện kịch bản: Cho xe buýt ổn định trên mặt đường tối thiểu 1 giây trước khi lấy ảnh và chọn khung bánh tiếp xúc mặt đường rõ, giữ góc ngang để xe vẫn che tầm nhìn.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đường chập tối giữa dãy nhà có cửa cuốn. Xe buýt chiếm phần lớn bề ngang, người áo nâu ở ngay trước bánh sau bên trái và lộ trọn dáng. Vệt phản sáng trên đường khá phẳng và giao thông vắng. Đúng phần người đi ngang xe buýt của S-01, chưa thấy rõ ô tô và dấu mưa.
- Nhận xét nhãn: Mask người tách được chân khỏi bánh và vạch vàng. Box 52 × 146 px và box xe buýt đều theo biên nhìn thấy, kể cả gương nhô phía phải. Giữ cả hai nhãn, không thấy ô tô có thể xác nhận.
- Cần cải thiện kịch bản: Đổi thời điểm chụp sang khi người đã di chuyển thêm khoảng 1,5 m về phía giữa đường. Giữ khoảng cách xe buýt 10–12 m để so sánh hai pha người trùng bánh và rời bánh.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Hai đèn đường tạo quầng mờ, đèn xe hắt thành vệt trắng gắt lên tường đá bên phải. Người ở trước thân xe buýt, một góc ô tô có đèn ló bên trái đuôi xe và có mảnh khác dưới gầm. Xe buýt chắn ngang đúng S-01, nhưng ánh hắt vào tường lấn át dấu hiệu mưa.
- Nhận xét nhãn: Giữ xe buýt và người vì mask bám hình và tách ở phần giao nhau. `car #17` có góc xe nhận ra được, box 23 × 29 px, visibility 26,5%, nên giữ làm ca che khuất khó. `car #2` chỉ cao 6 px và visibility 2,8%, nên lọc khỏi tập chính.
- Cần cải thiện kịch bản: Dời đầu xe buýt cách tường đá khoảng 1 m và đổi vị trí ô tô ở nhánh trái để ca tiếp theo lộ 40–60% thân ô tô, vẫn giữ một ca ló mép để so sánh.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Bối cảnh tối có tường đá và đèn hắt phía phải. Người bước ở trước nửa trái xe buýt, ô tô đỏ hiện ở nhánh phải và bị khung ảnh cắt một phần. S-01 thể hiện đủ người, xe buýt chắn ngang và ô tô, nhưng mưa khó thấy và đường phản sáng khá đều.
- Nhận xét nhãn: Mask người và xe buýt bám sát hai dáng dù box chồng. `car #14` chạm đúng biên phải ảnh, box 181 × 59 px và visibility 96,8%. Giữ box theo phần thân lộ và không kéo sang vệt đèn.
- Cần cải thiện kịch bản: Dời đường chạy của ô tô đỏ khoảng 1 m về phía trong khung, rồi lấy một khung khi xe hiện trọn mép phải và một khung khi xe còn bị biên ảnh cắt.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đèn hắt sáng trên tường và bó vỉa chạy từ góc trái vào dưới thân xe buýt. Người đang bước bên phải cạnh bánh trước, tương phản khá rõ. Mặt đường có vệt sáng nhưng hạt mưa khó thấy. Xe chắn ngang đúng S-01, bánh xe sát mép vỉa trông gượng và chưa thấy ô tô.
- Nhận xét nhãn: Mask người giữ đủ đầu và chân dù viền phải của người nằm gần đầu xe buýt. Box người 38 × 122 px, visibility 99,9%, đủ rõ để giữ cùng mask xe buýt. Không thấy xe con tách được khỏi nền.
- Cần cải thiện kịch bản: Đổi góc giữa thân xe buýt và hướng nhìn từ gần vuông góc sang khoảng 75°, sau đó dịch điểm đặt vào lòng đường để hai bánh tránh bó vỉa trái.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đường khu nhà thấp lúc tối, dưới gầm xe có đốm sáng phản trên mặt đường. Xe buýt nằm ngang và người áo nâu bước tới mép phải làn. Người thứ hai áo xanh đứng trọn dáng trên vỉa, cạnh ghế. Khớp phần xe buýt và người băng qua của S-01 và có thêm người, nhưng người áo xanh không bị xe che. Chưa thấy ô tô hoặc hạt mưa rõ.
- Nhận xét nhãn: Mask phân biệt được người áo nâu gần bánh xe và người áo xanh trước hàng cây. Hai box 48 × 145 px và 53 × 187 px đều bao sát dáng đứng hoặc bước, visibility lần lượt 99,9% và 100%. Giữ cả hai người lẫn xe buýt.
- Cần cải thiện kịch bản: Dời điểm xuất phát người thứ hai về phía sau đầu xe buýt, vẫn trên vỉa. Lấy ba khung trước khi ló ra, khi lộ khoảng một nửa thân và khi thấy toàn thân.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Cảnh chập tối cạnh dãy tường gạch lợp ngói. Người áo nâu đang bước qua vạch vàng ở bên trái, trước phần đuôi xe buýt. Xe buýt nằm ngang đúng S-01, nhưng đường trống và những mảng phản sáng dài thiếu hạt mưa rõ nên cảnh mưa chưa thuyết phục.
- Nhận xét nhãn: Box người 53 × 148 px chứa đủ hai chân bước và mask không dính vạch vàng hoặc bánh xe. Mask xe buýt giữ đường nóc và hai bánh, đủ rõ để giữ. Không có dáng ô tô rõ ở phần đường nhìn thấy.
- Cần cải thiện kịch bản: Lấy hai thời điểm cách nhau 0,5 giây khi người đi tiếp qua vạch vàng. Dùng thêm một mẫu người mặc áo mưa sáng màu ở lượt chạy khác để giảm lặp người áo nâu.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đèn đường làm vạch kẻ và mũi tên rẽ nổi rõ, nền có hàng rào sáng và cây bên phải. Xe buýt lớn che ngang hướng đi, người lộ trọn dáng trước hông xe. Bánh sau trông sát bó vỉa trái. Khớp xe buýt và người của S-01, nhưng mặt đường chủ yếu có đốm phản sáng và không thấy xe con.
- Nhận xét nhãn: Box xe buýt rộng 726 px và đi tới gương phải, mask bám thân dù nền sáng. Box người 52 × 163 px và mask tách rõ bàn chân khỏi vạch làn. Giữ cả hai nhãn, chưa thấy vật khác đủ rõ để gán thêm.
- Cần cải thiện kịch bản: Đưa xe buýt về 12 m và đặt góc ngang khoảng 80° so với hướng nhìn. Lấy ảnh khi người vừa vượt qua mũi tên rẽ để có khung với khoảng trống rõ hơn quanh hai đầu xe.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Giao lộ tối với đèn đỏ và nhà gạch có cửa sáng. Xe buýt ngang ngay vùng vạch giao lộ, người đi ngang trước giữa thân, nhìn gần như nghiêng hẳn nên dáng rất hẹp. Có ánh đỏ hắt nhẹ trên nền đường nhưng không thấy ô tô đang chờ ở các nhánh lộ ra. Đúng pha chính của S-01 với giao thông trong khung còn thưa.
- Nhận xét nhãn: Box người chỉ rộng 27 px nhưng cao 126 px, visibility 100%. Mask giữ được dáng nghiêng từ đầu đến bàn chân nên giữ. Box và mask xe buýt bám đường viền và không ăn sang đèn tín hiệu phía nền.
- Cần cải thiện kịch bản: Bố trí hai ô tô dừng ở nhánh có đèn đỏ, cách camera khoảng 18–25 m. Giữ người phía trước xe buýt và lấy ảnh khi còn thấy đèn hậu của ít nhất một ô tô.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới dầm cầu có ánh đèn vàng, cột bê tông nằm sát phía đầu xe buýt. Người đang bước ngay trước bánh phía phải. Xa hơn còn khoảng đường tối, mặt đường hắt sáng và vắng xe con. Xe buýt chắn ngang đúng S-01, phần có mái làm dấu hiệu mưa ngoài trời khó quan sát.
- Nhận xét nhãn: Mask xe buýt theo thân và gương dù box chạm vùng cột, mask không tô lên cột. Box người 41 × 128 px giữ đủ bước chân, visibility 100%. Giữ hai nhãn, không thấy ô tô tách khỏi nền phía sau.
- Cần cải thiện kịch bản: Dời điểm giao cắt ra khỏi mép cầu khoảng 5 m, giữ dầm ở phần xa của khung. Đặt một đèn ngoài trời soi ngang làn và thử mưa mức 60 để thấy cả người lẫn hạt mưa.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Trời tối ở giao lộ trước cầu, đèn pha ô tô xanh rọi sáng mặt đường bên trái. Đầu ô tô ló sau đuôi xe buýt, còn người đang bước trước bánh sau, không bị che thân. Bố cục ba lớp và ca ô tô bị xe buýt che phù hợp S-01, hạt mưa vẫn khó thấy.
- Nhận xét nhãn: Giữ `car #4` với box 129 × 77 px và visibility 58%, vì thấy rõ đầu và đèn xe. Mask dừng tại phần thân bị xe buýt che. `car #2` chỉ 9 pixel, box 6 × 2 px và visibility 0,1%, nên lọc. Mask người và xe buýt tách được ở phần dáng chồng lên hông xe.
- Cần cải thiện kịch bản: Giữ ca ô tô xanh lộ đầu. Dịch xe khuất gần như hoàn toàn sang nhánh phải khoảng 1–2 m để trong lần chạy sau còn thấy một góc thân xe ngoài mép xe buýt.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, đèn ốp tường tạo chênh lệch mạnh giữa tường trắng bên phải và cột tối bên trái. Cột che phần đuôi xe buýt. Người bước trước bánh phải và thấy đủ dáng. Đúng quan hệ người đi trước xe buýt của S-01, nhưng khung ở trong hầm, không thấy mưa ngoài trời hoặc xe con.
- Nhận xét nhãn: Mask xe buýt cắt đúng theo biên cột, visibility 86,2%, và phần thân còn lại đủ rõ để giữ. Box người 44 × 137 px cùng mask ôm dáng, bóng cột không cắt vào nhãn người. Chưa thấy xe con để thêm nhãn.
- Cần cải thiện kịch bản: Giữ ca cột che đuôi và lấy thêm một khung khi camera tiến 2 m theo làn, để thấy nhiều thân xe hơn ở mép cột. Bổ sung một lượt tương tự ngoài miệng hầm cho phần đêm mưa của S-01.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Bối cảnh tối dưới dầm thép nhưng đường khá sáng, với ghế và cây bên trái, cửa xanh bên phải. Xe buýt ngang qua vạch đôi, đầu và bánh trước trông sát vỉa. Người áo nâu ngang giữa thân xe. Khớp chủ thể S-01 nhưng ánh sáng khá đều, mưa khó thấy và chưa thấy xe con.
- Nhận xét nhãn: Mask người bám từ đầu tới chân trước thân xe, box 49 × 153 px vừa dáng. Mask xe buýt giữ cạnh gương nhô gần cửa xanh, không tô phần cửa. Giữ hai nhãn, vùng sau cửa kính và dưới gầm không cho thấy ô tô riêng có thể xác nhận.
- Cần cải thiện kịch bản: Dời đầu xe buýt cách vỉa thêm 0,75 m và cho một xe con dừng cách camera khoảng 20 m ở phần làn còn thấy bên trái. Giữ người băng ngang qua vạch giữa.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trong hầm tối, một cột rất lớn chia thân xe buýt thành hai phần nhìn thấy. Người ở ngay trước vùng bóng của cột, chỉ hiện như dáng sẫm trên RGB. Đèn trần chiếu dọc tường và mặt đường bóng. Có người và xe buýt chắn ngang theo S-01, nhưng đây là ca thiếu sáng trong hầm và không thấy xe con hoặc mưa ngoài trời.
- Nhận xét nhãn: Mask vàng loại phần cột dù box bao cả hai mảnh xe, visibility xe buýt 66%. Mask người vẫn bám dáng 53 × 150 px và visibility hình học là 100%, dù nhìn bằng mắt rất khó vì thiếu tương phản. Giữ hai nhãn làm ca khó.
- Cần cải thiện kịch bản: Lấy thêm một khung khi người tiến 1–1,5 m ra khỏi bóng cột, rồi thử tăng ánh sáng bên hông người khoảng 25% để có cặp ảnh cùng bố cục với hai mức tương phản.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Giao lộ rất tối, vạch sang đường nổi ở tiền cảnh. Người bước ở sát mép xa của vạch, trước đầu xe buýt đang chắn ngang. Ô tô đỏ ló một phần ở nhánh phải và đèn pha quét ngang đường. Đúng phần giao cắt và che khuất của S-01, nhưng người thiếu sáng và không thấy rõ hạt mưa.
- Nhận xét nhãn: Box người 33 × 117 px theo dáng tối, mask giữ đủ chân. Giữ `car #6` vì thấy một phần thân và bánh, box 57 × 36 px và visibility 45,7%. Lọc `car #2` vì chỉ 7 pixel, box 3 × 3 px và visibility 0,2%. Mask xe buýt không kéo ra vùng đèn hắt.
- Cần cải thiện kịch bản: Dời đường đi của người khoảng 1 m về phía giữa vạch sang đường và thêm nguồn sáng ngang từ lề. Giữ ô tô đỏ lộ một phần, thử mưa mức 60 để kiểm tra độ rõ ở vùng đèn pha.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đường tối dưới dầm cầu, đèn làm vạch vàng và mặt đường có nhiều mảng sáng. Xe buýt ngang trước camera, người bước gần giữa khung. Dưới cầu phía xa bên trái chỉ thấy một chấm tối đỏ. Khớp xe buýt và người của S-01, nhưng trong vùng có mái khó nhận ra mưa và ô tô xa không đủ nét.
- Nhận xét nhãn: Mask xe buýt theo thân, gương và bánh, box người 48 × 146 px bao sát dáng bước và mask người tách khỏi hông xe. `car #4` có visibility 100% nhưng chỉ 27 pixel trong box 9 × 4 px. Lọc nhãn ô tô này khỏi tập chính vì kích thước, giữ xe buýt và người.
- Cần cải thiện kịch bản: Đưa ô tô bên trái vào khoảng cách 18–22 m và kiểm tra khi xuất ảnh 960 × 540 xem chiều rộng và chiều cao của box có đạt khoảng 20 px trở lên để nhận dạng.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Tường tối tiền cảnh bên trái che phần đuôi xe buýt. Người xuất hiện ngay sau mép tường theo hướng nhìn và chìm trong bóng, chỉ vùng chân có phản sáng gần đó. Khung khớp xe buýt chắn ngang và người của S-01, mặt đường bóng nhưng hạt mưa khó thấy và không có ô tô nhận ra được.
- Nhận xét nhãn: Mask xe buýt bám biên tường, visibility 79,7%. Box 29 × 131 px và mask người vừa với dáng sẫm, visibility vẫn 100% vì người không mất phần thân theo mask. Giữ cả hai nhãn làm ca thiếu sáng và che khuất xe.
- Cần cải thiện kịch bản: Dịch vị trí camera sang phải khoảng 0,5 m trong cùng làn và lấy một khung khi người đã bước thêm khoảng 1 m ra vùng sáng. Giữ khung hiện tại để đối chiếu mức che của tường.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Cảnh chập tối trước mặt tiền bo góc với cửa cuốn. Xe buýt chắn ngang vạch đôi, người áo nâu đang bước sát đầu xe. Một người áo sẫm đứng trên vỉa ở mép phải và thấy toàn thân. Đúng phần xe buýt và người qua đường của S-01, nhưng người thứ hai không bị che, mặt đường sáng loang và không thấy xe con.
- Nhận xét nhãn: Mask và box bao sát cả hai người. `person #29` ở vỉa phải có box 40 × 92 px và visibility 99,9%, đủ lớn để giữ. Mask xe buýt không lẫn vào người ở mép phải. Không thấy ô tô cần bổ sung nhãn.
- Cần cải thiện kịch bản: Dời người thứ hai từ trước cửa cuốn về vị trí khuất sau đầu xe buýt khoảng 1–2 m, rồi lấy ảnh ở pha vừa ló khỏi mép xe. Giữ người áo nâu đi qua gần đầu xe như khung này.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Đèn tín hiệu và đèn đường nổi trên nền trời tối. Xe buýt chắn ngang lối vào giao lộ, đầu gần cột đèn trắng bên phải. Người đang bước trước bánh sau và hòa màu với vùng tối trên thân xe. Có vệt đèn phản trên mặt đường nhưng hạt mưa và ô tô đều khó thấy. S-01 đạt phần bố trí người và xe buýt.
- Nhận xét nhãn: Box người 40 × 131 px và mask giữ đủ dáng trước bánh trong vùng tương phản thấp. Mask xe buýt bám hông và gương, không ăn sang cột đèn. Giữ hai nhãn, không tính đốm sáng sau kính là xe con.
- Cần cải thiện kịch bản: Dịch đầu xe buýt cách cột đèn thêm khoảng 0,75 m và cho một ô tô chờ ở nhánh trái giao lộ cách camera khoảng 20 m, với phần thân nằm ngoài đuôi xe buýt.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đèn pha hắt một mảng trắng gắt lên tường đá bên phải. Xe buýt nằm ngang gần tường, người bước qua vạch trắng trước bánh bên phải. Một vệt tối lộ dưới đuôi xe, mặt đường phản sáng và hạt mưa chưa rõ. Đúng phần người và xe buýt của S-01, nhưng hình ô tô phía sau thiếu dấu hiệu để nhìn ra.
- Nhận xét nhãn: Giữ xe buýt và người vì mask bám dáng và box người 38 × 117 px theo sát chân. Lọc `car #2` khỏi tập chính vì box 81 × 11 px và visibility 9,4%, RGB chỉ còn dải tối dưới gầm.
- Cần cải thiện kịch bản: Dời đầu xe buýt cách tường khoảng 1 m để bớt ánh đèn dội vào tường, rồi dịch ô tô phía sau sang trái 1–2 m để lộ góc xe ngoài mép đuôi.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: **(1) Mưa khó nhận ra.** Phần lớn khung ngoài trời có mặt đường bóng hoặc vệt đèn loang, nhưng hạt mưa ít tách khỏi nền. Các ảnh 08, 22 và 24 nằm trong hầm nên không cho thấy mưa ngoài trời. **(2) Bố cục và người lặp lại.** Cả 30/30 ảnh có xe buýt trắng-xanh nằm ngang và người chính áo nâu nhìn thấy gần như toàn thân (visibility 99,9–100%). Có 28 ảnh chỉ thấy một người. Hai ảnh 16 và 28 có người thứ hai, cả hai người thứ hai đều lộ gần như toàn thân. Một số khung như 02, 15 và 23 có bánh hoặc đầu xe quá sát bó vỉa. **(3) Ô tô hiện diện ít và hay bị che.** Nhãn ghi 14 ô tô có pixel nhìn thấy, nằm trong 10/30 ảnh. Trong 14 nhãn đó, 7 có visibility dưới 25% và thêm 1 ô tô xa chỉ 9 × 4 px dù visibility 100%. Giữ 6 nhãn ô tô còn lại theo nhận xét từng ảnh. Box và số pixel của cả 76 đối tượng có phần nhìn thấy khớp với mask instance, và mask lớp khớp lớp của từng instance trên cả 30 ảnh.
- Tình huống còn thiếu: Thiếu chuỗi người phụ khuất sau xe buýt rồi ló đầu, nửa thân và toàn thân. Cũng thiếu những khung mưa thấy rõ trong luồng đèn ngoài trời và giao lộ có nhiều ô tô nhận dạng được đồng thời. Hai ca người khó thấy ở ảnh 24 và 27 chủ yếu do bóng tối, trong khi mask vẫn cho visibility 100%.
- Đề xuất kịch bản cho lần chạy sau: Giữ Town03 và camera theo S-01. Tạo các lượt ở đường thẳng, giao lộ có vạch qua đường và ngoài miệng hầm. Thử các mức mưa 42, 60 và 75, với hai mức sáng chập tối −8° và tối hơn −15°. Đặt xe buýt ở 10–12 m, chừa tối thiểu 0,5 m tới bó vỉa hoặc tường khi bố trí xe chắn ngang. Chọn thêm 2–4 ô tô ở các làn nhìn thấy, thay mẫu người đi bộ và lấy cùng một chuỗi trước, trong và sau lúc người thứ hai ló khỏi xe. Giữ riêng các ca che khuất còn nhận dạng được và lọc các mảnh vài pixel khỏi tập nhận diện chính. Đây là giá trị đề xuất cho lượt chạy mới. Số liệu quan sát ở trên chỉ tính trên 30 ảnh review.
