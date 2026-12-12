Phan tich loi bai Lich truc Grab

1 So do tham chieu cua make_board 3 trong ma cu
List ngoai co 3 o o vi tri 0 1 2 nhung ca 3 o deu tro cung vao 1 list con duy nhat trong bo nho
Khi kiem chung bang board[0] is board[1] thi ket qua la True nen sua mot ngay la tat ca cac ngay deu bi sua theo

2 Viet lai make_board va kiem chung
Dung vong lap tao tung list rong moi cho moi ngay khi kiem chung lai bang board[0] is board[1] ket qua tra ve False la dung

3 Chay tay remove_absent cu voi ["An", "Bình", "Chi", "Dũng", "Em"] vang ["Bình", "Chi"]
Luot 1 chi so 0 xet "An" khong vang giu nguyen ["An", "Bình", "Chi", "Dũng", "Em"]
Luot 2 chi so 1 xet "Bình" bi xoa list don trai thanh ["An", "Chi", "Dũng", "Em"] luc nay "Chi" nhay ve chi so 1
Luot 3 vong lap tang chi so len 2 nen xet luon "Dũng" va bo qua "Chi" dang o chi so 1

4 Truong hop ["An", "An", "Bình", "An"] va vang An
Ma hien tai se tra ve ["An", "Bình"] vi "An" thu hai bi don len vi tri vua xoa nen bi bo sot

5 Sua remove_absent va danh gia Big O
Tao mot list phu luu nhung tai xe khong vang roi gan lai bang cu phap drivers[:] = kept de sua truc tiep tren vung nho cua list cu
Kiem chung id list truoc va sau khi goi ham bang toan tu is cho ket qua True
Do phuc tap thoi gian la O n neu chuyen absent thanh set de tra cuu

6 Bon bo du lieu thu va ket qua mong doi
Vang hai nguoi lien nhau ["An", "Bình", "Chi", "Dũng", "Em"] vang ["Bình", "Chi"] ra ["An", "Dũng", "Em"]
Ten trung nhieu lan ["An", "An", "Bình", "An"] vang ["An"] ra ["Bình"]
Khong ai vang ["An", "Bình"] vang [] ra ["An", "Bình"]
Ca danh sach vang ["An", "Bình"] vang ["An", "Bình"] ra []