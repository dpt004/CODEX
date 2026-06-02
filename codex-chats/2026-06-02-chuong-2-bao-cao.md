# Huong dan bao cao - Chuong 2

Ngay tao: 2026-06-02
Noi dung: phan huong dan chi tiet cho `CHUONG 2: TRIEN KHAI VA PHAN TICH` cua bao cao app co tuong AI.

## CHUONG 2: TRIEN KHAI VA PHAN TICH

### 2.1. Cau truc chuong trinh

Ung dung duoc chia thanh ba phan chinh:

```text
CoTuongGame  -> xu ly luat choi
CoTuongAI    -> xu ly tri tue nhan tao
CoTuongApp   -> xu ly giao dien
```

Cu the:

#### CoTuongGame

Lop nay chiu trach nhiem quan ly toan bo logic tro choi:

- Luu ban co.
- Luu luot di hien tai.
- Luu lich su nuoc di.
- Sinh nuoc di hop le.
- Kiem tra chieu.
- Kiem tra thang thua.
- Thuc hien va hoan tac nuoc di.

Cau trinh bay:

> Lop `CoTuongGame` dong vai tro la phan loi cua tro choi. Lop nay khong phu thuoc vao giao dien ma chi xu ly luat co, trang thai ban co va ket qua van dau.

#### CoTuongAI

Lop nay xu ly phan may suy nghi.

Nhiem vu chinh:

- Lay tat ca nuoc di hop le cua may.
- Gia lap tung nuoc di.
- Dung Minimax de danh gia tuong lai.
- Dung Alpha-Beta de giam so nhanh can duyet.
- Chon nuoc di co diem tot nhat.

Cau trinh bay:

> Lop `CoTuongAI` la phan tri tue nhan tao cua ung dung. Lop nay su dung trang thai ban co tu `CoTuongGame` de tim nuoc di tot nhat cho may.

#### CoTuongApp

Lop nay xu ly giao dien:

- Ve ban co.
- Ve quan co.
- Nhan thao tac bam chuot.
- Hien thi trang thai van co.
- Hien thi bien ban nuoc di.
- Goi `CoTuongGame` va `CoTuongAI` khi can.

Cau trinh bay:

> Lop `CoTuongApp` la phan giao dien. No giup nguoi dung tuong tac voi chuong trinh, nhung khong truc tiep quyet dinh luat choi hay nuoc di cua AI.

### 2.2. Bieu dien ban co va quan co

Ban co tuong co kich thuoc:

```text
10 hang x 9 cot
```

Trong chuong trinh, ban co duoc luu bang danh sach hai chieu:

```python
self.board = [[None for _ in range(BOARD_COLS)] for _ in range(BOARD_ROWS)]
```

Y nghia:

- `BOARD_ROWS = 10`
- `BOARD_COLS = 9`
- `None` nghia la o trong.
- Neu o co quan thi luu mot doi tuong `QuanCo`.

Moi quan co duoc bieu dien boi class `QuanCo`:

```python
@dataclass(frozen=True)
class QuanCo:
    color: str
    kind: str
```

Trong do:

- `color`: mau quan co, Do hoac Den.
- `kind`: loai quan co.

Ky hieu cac loai quan:

```text
K -> Tuong
A -> Si
B -> Tuong
R -> Xe
H -> Ma
C -> Phao
P -> Tot
```

Moi nuoc di duoc bieu dien bang class `NuocDi`:

```python
@dataclass
class NuocDi:
    start: Position
    end: Position
    piece: QuanCo
    captured: Optional[QuanCo] = None
```

Y nghia:

- `start`: vi tri bat dau.
- `end`: vi tri ket thuc.
- `piece`: quan duoc di chuyen.
- `captured`: quan bi an neu co.

Cau trinh bay:

> Trang thai ban co duoc bieu dien bang ma tran 10x9. Moi o co the trong hoac chua mot quan co. Cach bieu dien nay giup chuong trinh de dang kiem tra quan tai tung vi tri, sinh nuoc di va cap nhat ban co sau moi luot.

### 2.3. Quy trinh xu ly mot nuoc di

Khi nguoi choi di mot nuoc, chuong trinh xu ly theo luong sau:

```text
Bam chuot
-> doi toa do pixel sang toa do ban co
-> chon quan
-> sinh nuoc di hop le
-> chon o dich
-> tao nuoc di
-> cap nhat ban co
-> kiem tra thang/thua
-> ve lai giao dien
-> may di neu van chua ket thuc
```

Cu the:

#### Buoc 1: Nguoi choi bam vao ban co

Ham xu ly la:

```python
khi_bam_ban_co()
```

Ham nay kiem tra:

- May co dang suy nghi khong.
- Van da ket thuc chua.
- Co dung luot nguoi choi khong.

Neu khong thoa dieu kien thi bo qua thao tac.

#### Buoc 2: Doi toa do chuot thanh toa do o co

Nguoi dung bam bang chuot, nen toa do ban dau la toa do pixel tren man hinh.

Chuong trinh chuyen sang toa do ban co bang ham:

```python
pixel_sang_toa_do()
```

Vi du:

```text
Pixel tren giao dien -> o co (x, y)
```

#### Buoc 3: Neu bam vao quan Do thi chon quan

Neu o dang bam co quan Do, chuong trinh luu lai quan dang chon:

```python
self.selected = pos
```

Sau do sinh danh sach nuoc di hop le:

```python
self.selected_moves = self.game.nuoc_di_hop_le_cho_quan(*pos)
```

#### Buoc 4: Neu bam vao o hop le thi di quan

Neu nguoi choi da chon quan va bam vao mot o thuoc danh sach `selected_moves`, chuong trinh goi:

```python
nguoi_choi_di()
```

Ham nay tao doi tuong `NuocDi`, roi goi:

```python
self.game.di_chuyen(move)
```

#### Buoc 5: Cap nhat ban co

Trong ham `di_chuyen`, chuong trinh:

- Di chuyen quan tu o cu sang o moi.
- An quan neu o dich co quan doi phuong.
- Luu nuoc di vao lich su.
- Doi luot.
- Kiem tra thang, thua, chieu hoac chieu bi.

#### Buoc 6: May di

Neu van chua ket thuc, chuong trinh goi:

```python
may_di()
```

May se dung AI de chon nuoc di.

Cau trinh bay ngan:

> Khi nguoi choi di mot nuoc, chuong trinh khong chi cap nhat vi tri quan co ma con kiem tra tinh hop le, kiem tra trang thai chieu, kiem tra thang thua, cap nhat giao dien va sau do kich hoat AI de may phan hoi.

### 2.4. Sinh nuoc di hop le

Day la phan quan trong trong logic co.

Mot nuoc di hop le phai thoa man hai dieu kien:

```text
1. Dung luat di chuyen cua quan co.
2. Khong lam Tuong cua minh bi chieu.
```

Quy trinh sinh nuoc di hop le:

```text
Lay quan dang xet
-> sinh nuoc di theo luat rieng cua quan do
-> thu tung nuoc di
-> kiem tra Tuong co bi chieu khong
-> hoan tac nuoc di thu
-> giu lai nuoc hop le
```

Trong code, ham chinh la:

```python
nuoc_di_hop_le_cho_quan()
```

Doan quan trong:

```python
self._thuc_hien_tam(move)
in_check = self.dang_bi_chieu(piece.color)
self._hoan_tac_tam(move)

if not in_check:
    legal.append(end)
```

Y nghia:

- Chuong trinh thu di nuoc do.
- Kiem tra sau khi di, Tuong minh co bi chieu khong.
- Sau do hoan tac lai de ban co tro ve trang thai ban dau.
- Neu khong bi chieu thi nuoc do duoc chap nhan.

Cau trinh bay:

> De dam bao nuoc di hop le, chuong trinh dung phuong phap thu va hoan tac. Moi nuoc di duoc gia lap tam thoi tren ban co, sau do chuong trinh kiem tra xem Tuong cua ben di co bi chieu hay khong. Neu khong bi chieu, nuoc di do duoc them vao danh sach hop le.

### 2.5. Sinh nuoc di theo tung quan

Moi loai quan co luat di rieng.

Trong chuong trinh, moi quan co mot ham rieng:

```text
_nuoc_quan_tuong()
_nuoc_quan_si()
_nuoc_quan_tuong_phong_thu()
_nuoc_quan_ma()
_nuoc_quan_xe()
_nuoc_quan_phao()
_nuoc_quan_tot()
```

Bang tuong ung:

```text
K -> _nuoc_quan_tuong
A -> _nuoc_quan_si
B -> _nuoc_quan_tuong_phong_thu
H -> _nuoc_quan_ma
R -> _nuoc_quan_xe
C -> _nuoc_quan_phao
P -> _nuoc_quan_tot
```

Chuong trinh dung bang tra:

```python
ham_sinh_nuoc = {
    "K": self._nuoc_quan_tuong,
    "A": self._nuoc_quan_si,
    "B": self._nuoc_quan_tuong_phong_thu,
    "H": self._nuoc_quan_ma,
    "R": self._nuoc_quan_xe,
    "C": self._nuoc_quan_phao,
    "P": self._nuoc_quan_tot,
}.get(piece.kind)
```

Cach nay giup code de doc hon so voi nhieu cau `if`.

Mot so luat quan trong:

#### Tuong

- Chi di trong cung.
- Di moi lan mot o ngang hoac doc.
- Khong duoc doi mat truc tiep voi Tuong doi phuong.

#### Si

- Chi di cheo trong cung.
- Moi lan di mot o cheo.

#### Tuong phong thu

- Di cheo hai o.
- Khong duoc qua song.
- Bi chan neu o giua duong di co quan.

#### Ma

- Di hinh chu L.
- Bi chan neu chan Ma co quan.

#### Xe

- Di ngang hoac doc khong gioi han.
- Dung khi gap quan can.
- Co the an quan doi phuong o duong di.

#### Phao

- Di nhu Xe khi khong an quan.
- Khi an quan, phai co dung mot quan lam ngoi o giua.

#### Tot

- Di thang mot o ve phia truoc.
- Sau khi qua song, duoc di ngang trai hoac phai.
- Khong duoc di lui.

### 2.6. AI chon nuoc di bang Minimax

Phan AI nam trong class:

```python
CoTuongAI
```

Ham chinh de may chon nuoc:

```python
chon_nuoc_di()
```

Quy trinh:

```text
Sinh tat ca nuoc di hop le cua may
-> thu tung nuoc
-> goi Minimax de danh gia
-> chon nuoc co diem cao nhat
```

Trong app:

- May cam quan Den.
- Nguoi choi cam quan Do.
- Diem duong: may co loi.
- Diem am: nguoi choi co loi.

Minimax hoat dong theo tu tuong:

```text
May: chon diem cao nhat
Nguoi choi: chon diem thap nhat
```

Vi du don gian:

```text
May co 2 nuoc A va B

Neu di A:
  Nguoi choi co the dap lai lam may con 20 diem

Neu di B:
  Nguoi choi co the dap lai lam may con -10 diem

May chon A vi 20 tot hon -10
```

Cau trinh bay:

> Minimax gia dinh rang ca hai ben deu choi toi uu. May se chon nuoc lam diem so cao nhat, con nguoi choi duoc gia dinh se chon nuoc lam diem so cua may thap nhat.

### 2.7. Alpha-Beta Pruning

Neu dung Minimax thuan tuy, so luong nuoc can xet tang rat nhanh khi do sau tang.

Vi du:

```text
Moi trang thai co khoang 30 nuoc di
Do sau 1: 30 trang thai
Do sau 2: 30 x 30 = 900 trang thai
Do sau 3: 30 x 30 x 30 = 27000 trang thai
```

Vi vay chuong trinh dung Alpha-Beta Pruning.

Y nghia:

- `alpha`: diem tot nhat hien tai cua may.
- `beta`: diem tot nhat hien tai cua nguoi choi.
- Neu mot nhanh chac chan khong anh huong den ket qua cuoi, chuong trinh bo qua nhanh do.

Dieu kien cat nhanh:

```python
if alpha >= beta:
    break
```

Cau trinh bay:

> Alpha-Beta Pruning giup giam so luong trang thai can duyet. No khong lam thay doi ket qua cua Minimax, nhung giup thuat toan chay nhanh hon bang cach bo qua cac nhanh khong can thiet.

### 2.8. Ham danh gia the co

Do khong the duyet den cuoi toan bo van co, AI can ham danh gia.

Ham chinh:

```python
danh_gia()
```

Muc dich:

```text
Cham diem ban co hien tai
```

Cach tinh:

```text
Diem = tong gia tri quan + diem vi tri
```

Gia tri quan vi du:

```text
Tuong: 10000
Xe: 520
Phao: 310
Ma: 300
Tuong phong thu: 120
Si: 120
Tot: 70
```

Neu quan thuoc may Den:

```text
Cong diem
```

Neu quan thuoc nguoi choi Do:

```text
Tru diem
```

Doan logic:

```python
gia_tri = PIECE_VALUES[piece.kind] + self._diem_vi_tri(piece, x, y)
diem += gia_tri if piece.color == BLACK else -gia_tri
```

Y nghia:

- May con nhieu quan manh thi diem tang.
- Nguoi choi con nhieu quan manh thi diem giam.
- Quan co vi tri tot duoc cong them diem.

Ham `_diem_vi_tri()` danh gia them:

- Tot qua song duoc cong diem.
- Xe, Phao, Ma gan trung tam duoc loi.
- Tuong duoc khuyen khich o gan giua cung.

Cau trinh bay:

> Ham danh gia la phan heuristic cua AI. No khong dam bao chinh xac tuyet doi, nhung giup may uoc luong ben nao dang co loi khi chua the tim den ket thuc van co.

### 2.9. Do kho cua AI

App co ba muc do kho:

```text
De  -> do sau 1
Vua -> do sau 2
Kho -> do sau 3
```

Trong code:

```python
DO_SAU_THEO_DO_KHO = {
    "De": 1,
    "Vua": 2,
    "Kho": 3,
}
```

Y nghia:

- Do sau cang thap: may di nhanh nhung kem hon.
- Do sau cang cao: may nhin truoc nhieu nuoc hon nhung tinh toan lau hon.

Cau trinh bay:

> Do kho cua AI duoc dieu chinh thong qua do sau tim kiem. Khi do sau tang, AI co kha nang xem xet nhieu tinh huong tuong lai hon, tuy nhien thoi gian xu ly cung tang theo.

### 2.10. Phan tich uu diem va han che

#### Uu diem

- Code chia ro phan luat choi, AI va giao dien.
- Co kiem tra nuoc di hop le.
- Co kiem tra chieu, chieu bi va thang thua.
- AI co the tu chon nuoc di.
- Co ap dung Minimax va Alpha-Beta dung voi noi dung mon AI.
- Co ham danh gia de xu ly khi khong the duyet het van co.

#### Han che

- AI chua that su manh.
- Do sau tim kiem con thap.
- Ham danh gia con don gian.
- Chua co du lieu khai cuoc.
- Chua dung Machine Learning.
- Chua co che do luu van dau.

#### Huong cai thien

- Toi uu ham danh gia.
- Tang do sau tim kiem.
- Them bang khai cuoc.
- Luu va tai lai van dau.
- Them thong ke so trang thai da duyet.
- Cai thien giao dien va trai nghiem nguoi dung.

## Cach noi chuong 2 khi thuyet trinh

> O chuong 2, em trinh bay cach trien khai va phan tich ung dung. Chuong trinh duoc chia thanh ba phan chinh: `CoTuongGame` xu ly luat choi, `CoTuongAI` xu ly tri tue nhan tao, va `CoTuongApp` xu ly giao dien.

> Ban co duoc bieu dien bang ma tran 10 hang va 9 cot. Moi o co the trong hoac chua mot quan co. Moi nuoc di duoc luu bang doi tuong `NuocDi`, gom vi tri bat dau, vi tri ket thuc, quan duoc di chuyen va quan bi an neu co.

> Khi nguoi choi bam vao ban co, chuong trinh doi toa do chuot thanh toa do o co. Neu nguoi choi chon quan Do, chuong trinh se sinh cac nuoc di hop le cua quan do. Moi nuoc di duoc thu tam thoi, sau do kiem tra xem Tuong co bi chieu hay khong. Neu khong bi chieu thi nuoc do duoc xem la hop le.

> Sau khi nguoi choi di, chuong trinh cap nhat ban co, kiem tra thang thua, chieu hoac chieu bi. Neu van chua ket thuc, may se su dung thuat toan Minimax ket hop Alpha-Beta de chon nuoc di.

> Phan AI se sinh tat ca nuoc di hop le cua may, thu tung nuoc va gia lap cac nuoc tiep theo. Khi dat den do sau gioi han, AI dung ham danh gia de cham diem ban co. Nuoc co diem cao nhat se duoc chon. Alpha-Beta giup giam so nhanh can duyet, lam cho AI chay nhanh hon.
