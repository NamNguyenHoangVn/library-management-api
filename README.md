# API Thư viện — dự án mẫu để deploy

<p align="center">
  Language / Ngôn ngữ: <a href="#english-documentation">English</a> · <a href="#tai-lieu-tieng-viet">Tiếng Việt</a>
</p>

<a id="english-documentation"></a>
## 🌐 English Documentation

### 1. Project overview

A book borrowing and return management API for a small library. This project has two goals:

**First — a course capstone.** It brings together more than just FastAPI: **programming
fundamentals** (loops, `if`, functions, lists/dicts), **file I/O** (CSV and JSON), **OOP**
(abstract classes, inheritance, polymorphism), **SQL** (`JOIN`, `GROUP BY`, aggregate
functions), and **FastAPI** (validation, status codes, ORM, migrations, relationships,
transactions, dependency injection, routers, JWT) in one runnable project. See the
[concept map](#8-concept-map) to find where each topic appears.

**Second — a deployment exercise.** The code is already implemented and runs, so you can
focus on deploying it instead of fixing bugs while learning deployment. Your job is to put it
online.

### 2. Run locally in 5 minutes

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env               # rồi mở ra sửa KHOA_BI_MAT
python -c "import secrets; print(secrets.token_urlsafe(48))"

alembic upgrade head               # tạo bảng
fastapi dev app/main.py
```

Open `http://127.0.0.1:8000/docs`.

Sample data is loaded automatically: **18 titles** (56 copies), **10 readers**, and **17 loan
records** spanning the last 40 days — including overdue loans and a locked reader account.
This is enough to see meaningful results from `/thong-ke` as soon as you open the API docs.

Two demo accounts are available:

| Username | Password | Role |
|---|---|---|
| `thuthu` | `thuthu123` | Librarian — full access |
| `khach` | `khach123` | Guest — can only browse books |

Click **Authorize** in the top-right corner of `/docs`, sign in as `thuthu`, and try the
endpoints.

### 3. Features

| Group | Endpoint | Access |
|---|---|---|
| Authentication | `POST /auth/dang-ky`, `POST /auth/dang-nhap`, `GET /auth/toi` | Public |
| Books | `GET /sach`, `GET /sach/{id}` | Public |
| | `POST /sach`, `PUT /sach/{id}`, `DELETE /sach/{id}` | Librarian |
| Readers | `GET/POST/PUT /doc-gia`, `GET /doc-gia/{id}/dang-muon` | Librarian |
| Loans | `GET /muon-tra`, `POST /muon-tra/muon`, `POST /muon-tra/tra/{id}` | Librarian |
| Statistics | `GET /thong-ke`, `GET /thong-ke/sach-muon-nhieu` | Public |
| | `GET /thong-ke/qua-han` | Librarian |
| File import/export | `GET /nhap-xuat/sach.csv`, `GET /nhap-xuat/bao-cao.json` | Public |
| | `POST /nhap-xuat/sach.csv` (upload a CSV file) | Librarian |
| System | `GET /health` | Public |

`GET /sach` supports searching by title or author (`?tim=`), filtering for books with
available copies (`?con_hang=true`), and pagination (`?bo_qua=&gioi_han=`).

The three statistics endpoints contain the project's most substantial SQL examples:

```
GET /thong-ke
{"so_dau_sach":18,"so_ban_sach":56,"so_doc_gia":10,
 "so_phieu_dang_muon":5,"so_phieu_qua_han":2,"tong_tien_phat":50000}

GET /thong-ke/sach-muon-nhieu?gioi_han=5          JOIN + GROUP BY + COUNT
 4  Lap Trinh Python Co Ban          Nguyen Van Hung
 3  Cau Truc Du Lieu Va Giai Thuat   Tran Minh Duc
 2  Dac Nhan Tam                     Dale Carnegie
 2  Mat Biec                         Nguyen Nhat Anh
 1  Cho Toi Xin Mot Ve Di Tuoi Tho   Nguyen Nhat Anh

GET /thong-ke/qua-han   [thu thu]                 viet bang SQL tay
[{"ma_dg":"DG004","ho_ten":"Pham Thu Dung","tieu_de":"Co So Du Lieu Quan He","han_tra":"2026-08-22"},
 {"ma_dg":"DG010","ho_ten":"Ngo Thi Nga","tieu_de":"De Men Phieu Luu Ky","han_tra":"2026-08-26"}]
```

`/thong-ke` uses `func.sum` to let the database calculate totals instead of loading the whole
table into Python and calling `sum()`. `/thong-ke/sach-muon-nhieu` uses a `LEFT JOIN`, so books
that have never been borrowed still appear with `so_luot_muon: 0`. `/thong-ke/qua-han` is
intentionally written as raw SQL using `text()` — some queries across three tables are easier
to read as SQL than as ORM code, and parameters are still passed through `:ten` placeholders
rather than string concatenation.

### 4. File import and export

A librarian shouldn't have to manually enter 500 books into `/docs`; they may already have a
spreadsheet.

```
GET  /nhap-xuat/sach.csv          tai toan bo danh muc ve
POST /nhap-xuat/sach.csv          tai mot file CSV len de nhap hang loat  [thu thu]
GET  /nhap-xuat/bao-cao.json      bao cao tong hop dang JSON
```

```
$ curl -O https://.../nhap-xuat/sach.csv
isbn,tieu_de,tac_gia,nam_xuat_ban,so_ban,so_ban_con
9786041234567,Doi Mua Bui,Duyen Anh,1992,3,3
9786041234574,So Do,Vu Trong Phung,1936,2,2
9786041234581,De Men Phieu Luu Ky,To Hoai,1941,5,4
...

$ curl -X POST -H "Authorization: Bearer $TOKEN" -F "file=@sach-moi.csv" .../nhap-xuat/sach.csv
{"da_them":2,"bo_qua_vi_trung_isbn":["9786041234567"]}
```

`app/nhap_xuat.py` works only with **strings and lists/dicts** — it does not depend on FastAPI
or the database. That lets you test `doc_sach_tu_csv()` directly without starting a server.

The importer handles common problems with user-supplied files:

| Situation | Handling |
|---|---|
| File is not a `.csv` | `422 Chi nhan file .csv` |
| File is too large | `413`, limited to 1 MB |
| File uses an encoding other than UTF-8 | `422 File phai luu bang ma UTF-8` |
| Excel file starts with a BOM | `decode("utf-8-sig")` removes it automatically |
| Required columns are missing | `422 File CSV thieu cot: isbn, tac_gia` |
| A row is blank or missing data | Skip that row; continue importing the others |
| A row has a duplicate ISBN | `rollback` that row and report it in `bo_qua_vi_trung_isbn` |

If row 47 of a 100-row import has a duplicate ISBN, the other 99 rows are still imported.
That is the difference between an endpoint that is usable and one that only works with
perfectly clean input.

### 5. Business rules implemented with OOP

`app/nghiep_vu.py` contains two class hierarchies. This is where OOP solves a real problem,
not just a problem added for practice.

**`QuyTacMuon`** — an abstract base class (`ABC`); each borrowing condition is a subclass:

```python
class QuyTacMuon(ABC):
    ly_do: str = "Khong dat dieu kien muon"

    @abstractmethod
    def dat(self, ngu_canh: NguCanhMuon) -> bool: ...

    def kiem_tra(self, ngu_canh: NguCanhMuon) -> None:
        if not self.dat(ngu_canh):
            raise HTTPException(status_code=409, detail=self.mo_ta(ngu_canh))


class ConBanDeMuon(QuyTacMuon):
    ly_do = "Sach da het ban de muon"

    def dat(self, ngu_canh: NguCanhMuon) -> bool:
        return ngu_canh.sach.so_ban_con > 0
```

`crud.muon_sach` does not need to know how many rules there are or what each one does:

```python
for quy_tac in QUY_TAC_CHO_MUON:
    quy_tac.kiem_tra(ngu_canh)
```

To add a rule, **add a class** and include it in the list. No changes are needed in `crud.py`.
Compare that with a 40-line function full of chained `if ... raise` statements.

**`ChinhSachPhat`** — a configurable late-fee calculation strategy:

```python
>>> PhatTheoNgay(5000).tinh(10)      # moi ngay 5.000d
50000
>>> PhatBacThang(5000).tinh(10)      # 7 ngay dau 5.000d, tu ngay 8 gap doi
65000
>>> PhatBacThang(5000).tinh(-2)      # tra som khong duoc thuong
0
```

Setting `CHINH_SACH_PHAT=bac_thang` in `.env` changes the calculation strategy. Nothing in
`crud.tra_sach` needs to change — it calls `chinh_sach.tinh(so_ngay_tre)` without caring which
class the object belongs to. That is **polymorphism**, and this is why it is useful.

### 6. Business rules

These rules are what make this more than a typical CRUD exercise. They can all be configured
through `.env`:

| Rule | On violation | Configuration |
|---|---|---|
| A book with no available copies cannot be borrowed | `409 Sach da het ban de muon` | |
| Each reader can hold at most 3 books | `409 Moi doc gia chi duoc giu toi da 3 cuon` | `SO_SACH_TOI_DA` |
| A reader cannot borrow the same book twice | `409 Doc gia dang muon cuon nay roi` | |
| A locked reader cannot borrow books | `409 The doc gia dang bi khoa` | |
| Loan period is 14 days from the checkout date | | `SO_NGAY_DUOC_MUON` |
| Late returns incur a 5,000 VND daily fee | added to `tien_phat` | `TIEN_PHAT_MOI_NGAY`, `CHINH_SACH_PHAT` |
| A returned loan cannot be returned again | `409 Phieu nay da tra roi` | |
| A book with an active loan cannot be deleted | `409 Sach dang duoc muon, khong xoa duoc` | |
| `so_ban` cannot be reduced below the number of copies currently on loan | `409` | |

When a book is borrowed, `so_ban_con` decreases by 1; when it is returned, it increases by 1.
Both operations happen in the **same transaction**, so a loan record can never be saved
without also decrementing the available-copy count.

### 7. Project structure

```
du-an-mau/
├── app/
│   ├── main.py          lắp router, CORS, /health, /thong-ke
│   ├── config.py        đọc mọi cấu hình từ biến môi trường
│   ├── database.py      engine, SessionLocal, Base
│   ├── models.py        4 bảng: nguoi_dung, sach, doc_gia, phieu_muon
│   ├── schemas.py       JSON vào / ra
│   ├── crud.py          truy vấn + điều phối nghiệp vụ
│   ├── nghiep_vu.py     OOP — lớp trừu tượng quy tắc mượn, chính sách phạt
│   ├── nhap_xuat.py     đọc ghi file CSV và JSON
│   ├── deps.py          lay_db()
│   ├── auth.py          bcrypt, JWT, phân quyền
│   ├── seed.py          dữ liệu mẫu — 18 sách, 10 độc giả, 17 phiếu mượn
│   └── routers/         auth, sach, doc_gia, muon_tra, nhap_xuat
├── alembic/             migration — cấu trúc bảng
├── tests/test_api.py    13 test chạy trên database trong RAM
├── .env.example         mẫu cấu hình, chép thành .env
├── .python-version      ghim Python 3.13 cho Render
├── render.yaml          để deploy lên Render
└── requirements.txt     đã ghim version
```

### 8. Concept map

This project introduces no new course concepts. It brings together what you have already
learned — open the corresponding file to see each concept in context:

| Course topic | Where it appears |
|---|---|
| Programming fundamentals: `if`, `for`, functions, lists/dicts | `nhap_xuat.doc_sach_tu_csv`, `crud.thong_ke`, throughout the project |
| Text file I/O | `nhap_xuat.luu_ra_file` — `open(..., encoding="utf-8")` |
| CSV I/O | `nhap_xuat.doc_sach_tu_csv`, `ghi_sach_ra_csv` — `csv.DictReader` / `DictWriter` |
| JSON I/O | `nhap_xuat.ghi_bao_cao_json` — `json.dumps` with `default=` for `date` |
| OOP: classes, inheritance, polymorphism, `ABC` | `app/nghiep_vu.py` — `QuyTacMuon` and `ChinhSachPhat` |
| OOP: `@dataclass`, `__repr__` | `NguCanhMuon`, `__repr__` in every model |
| FastAPI, `/docs`, status codes | `app/main.py`, all routers — 200/201/204/401/403/404/409/422 |
| Path and query parameters | `Path(gt=0)`, `Query(default=20, ge=1, le=100)` in `routers/sach.py` |
| Pydantic input validation | `app/schemas.py`: `Field(pattern=r"^DG\d{3,}$")`, `EmailStr`, `ge`/`le` |
| Full CRUD, `exclude_unset` | `crud.sua_sach`, `crud.sua_doc_gia` |
| SQL: `JOIN`, `GROUP BY`, `COUNT` | `crud.sach_muon_nhieu`, `crud.doc_gia_qua_han` (raw SQL via `text()`) |
| SQLAlchemy models and sessions | `app/models.py`, `app/database.py` |
| Alembic migrations | `alembic/versions/`; startup instructions run `alembic upgrade head` |
| One-to-many relationships, `cascade` | `Sach.phieu_muon`, `DocGia.phieu_muon`, `PhieuMuon.sach` |
| Transactions, `rollback`, `409` | `crud.tao_sach`, `crud.muon_sach` — update `so_ban_con` in the same transaction as the loan record |
| `selectinload` to prevent N+1 queries | `crud.liet_ke_phieu` |
| Dependency injection | `app/deps.py`, `Depends(lay_db)` in every endpoint |
| `APIRouter`, `app/` structure | `app/routers/` — 4 routers |
| JWT, bcrypt, 401 vs. 403 | `app/auth.py`, `routers/auth.py`, `dependencies=[Depends(chi_thu_thu)]` |
| Configuration and deployment | `app/config.py`, `.env.example`, `render.yaml` |
| Testing | `tests/test_api.py` — `dependency_overrides` and in-memory SQLite |

The **only** part not covered in the course is the set of business rules in the table above.
That is also the part you will need to think through when building your own project.

### 9. Configuration

Every setting in `app/config.py` is read from an environment variable. Environment variable
names are uppercase and match their corresponding setting names.

| Variable | Default | Description |
|---|---|---|
| `CHUOI_KET_NOI` | `sqlite:///./thu_vien.db` | Database connection string |
| `KHOA_BI_MAT` | *(placeholder string)* | JWT signing key — **must be changed** |
| `SO_PHUT_HET_HAN` | `30` | Token expiration time in minutes |
| `NGUON_CHO_PHEP` | `*` | CORS origins, comma-separated |
| `TIEN_PHAT_MOI_NGAY` | `5000` | Daily late fee (VND) |
| `CHINH_SACH_PHAT` | `theo_ngay` | `theo_ngay` or `bac_thang` |
| `SO_NGAY_DUOC_MUON` | `14` | Loan period in days |
| `SO_SACH_TOI_DA` | `3` | Maximum books a reader can hold |
| `TAO_DU_LIEU_MAU` | `true` | Load sample books and accounts; set to `false` in production |

**Never commit the `.env` file.** It is already excluded by `.gitignore`.

### 10. Run the tests

```bash
pip install -r requirements-dev.txt
pytest -q
```

```
12 passed
```

Tests use an in-memory `sqlite://` database through `dependency_overrides`, so they do not
touch `thu_vien.db`.

### 11. Change the database

No code changes are needed; just change one environment variable:

```
CHUOI_KET_NOI=postgresql+psycopg://user:matkhau@host:5432/thu_vien
```

`app/database.py` contains a `chuan_hoa()` helper for an easy-to-miss detail: Render provides
connection strings starting with `postgres://`, while SQLAlchemy 2.0 expects
`postgresql://`. Without this helper, deployment fails with `NoSuchModuleError`.

### 12. Technical notes

`tien_phat` uses `Integer` because amounts are whole VND, with no fractional units. For
currencies with fractional units (such as USD or EUR), use `Numeric` — **never `Float`**.

`pool_pre_ping=True` in `create_engine` handles database connections that free hosting
platforms may close while idle. It checks a connection before use and reconnects if it is no
longer alive.

`Base.metadata.create_all()` is **not** called anywhere. Alembic alone manages the database
schema. Run `alembic upgrade head` before starting the app.

This project **does not use Docker**. Render runs Python directly, so `requirements.txt` and
`startCommand` are sufficient.

---

<a id="tai-lieu-tieng-viet"></a>
## 🇻🇳 Tài liệu Tiếng Việt

### 1. Giới thiệu dự án

API quản lý mượn trả sách của một thư viện nhỏ. Hai vai:

**Một — bản tổng hợp cả khoá.** Không chỉ phần FastAPI: **kiến thức lập trình cơ bản**
(vòng lặp, `if`, hàm, list/dict), **đọc ghi file** (CSV và JSON), **OOP** (lớp trừu tượng,
kế thừa, đa hình), **SQL** (`JOIN`, `GROUP BY`, hàm tổng hợp) và **FastAPI** (validate, mã
trạng thái, ORM, migration, quan hệ, transaction, dependency injection, router, JWT) — tất cả
nằm trong một dự án chạy được. Xem [bản đồ kiến thức](#8-bản-đồ-kiến-thức) để biết chỗ nào là
của buổi nào.

**Hai — dự án để tập deploy.** Code đã viết xong và chạy được, nên hôm nay bạn không phải
vừa sửa bug vừa học deploy. Việc của bạn là đưa nó lên internet.

### 2. Chạy trên máy trong 5 phút

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env               # rồi mở ra sửa KHOA_BI_MAT
python -c "import secrets; print(secrets.token_urlsafe(48))"

alembic upgrade head               # tạo bảng
fastapi dev app/main.py
```

Mở `http://127.0.0.1:8000/docs`.

Dữ liệu mẫu nạp sẵn: **18 đầu sách** (56 bản), **10 độc giả**, và **17 phiếu mượn** rải trong
40 ngày qua — trong đó có phiếu đang quá hạn và một thẻ bị khoá. Đủ để `/thong-ke` ra số có
nghĩa ngay lần đầu mở.

Hai tài khoản có sẵn:

| Tài khoản | Mật khẩu | Quyền |
|---|---|---|
| `thuthu` | `thuthu123` | Thủ thư — làm được mọi thứ |
| `khach` | `khach123` | Khách — chỉ xem sách |

Bấm **Authorize** ở góc trên bên phải trang `/docs`, đăng nhập bằng `thuthu`, rồi thử các
endpoint.

### 3. Nó làm được gì

| Nhóm | Endpoint | Quyền |
|---|---|---|
| Xác thực | `POST /auth/dang-ky`, `POST /auth/dang-nhap`, `GET /auth/toi` | công khai |
| Sách | `GET /sach`, `GET /sach/{id}` | công khai |
| | `POST /sach`, `PUT /sach/{id}`, `DELETE /sach/{id}` | thủ thư |
| Độc giả | `GET/POST/PUT /doc-gia`, `GET /doc-gia/{id}/dang-muon` | thủ thư |
| Mượn trả | `GET /muon-tra`, `POST /muon-tra/muon`, `POST /muon-tra/tra/{id}` | thủ thư |
| Thống kê | `GET /thong-ke`, `GET /thong-ke/sach-muon-nhieu` | công khai |
| | `GET /thong-ke/qua-han` | thủ thư |
| Nhập xuất file | `GET /nhap-xuat/sach.csv`, `GET /nhap-xuat/bao-cao.json` | công khai |
| | `POST /nhap-xuat/sach.csv` (tải file CSV lên) | thủ thư |
| Hệ thống | `GET /health` | công khai |

`GET /sach` có tìm kiếm theo tiêu đề hoặc tác giả (`?tim=`), lọc sách còn bản
(`?con_hang=true`), và phân trang (`?bo_qua=&gioi_han=`).

Ba endpoint thống kê là chỗ SQL "nặng" nhất của dự án:

```
GET /thong-ke
{"so_dau_sach":18,"so_ban_sach":56,"so_doc_gia":10,
 "so_phieu_dang_muon":5,"so_phieu_qua_han":2,"tong_tien_phat":50000}

GET /thong-ke/sach-muon-nhieu?gioi_han=5          JOIN + GROUP BY + COUNT
 4  Lap Trinh Python Co Ban          Nguyen Van Hung
 3  Cau Truc Du Lieu Va Giai Thuat   Tran Minh Duc
 2  Dac Nhan Tam                     Dale Carnegie
 2  Mat Biec                         Nguyen Nhat Anh
 1  Cho Toi Xin Mot Ve Di Tuoi Tho   Nguyen Nhat Anh

GET /thong-ke/qua-han   [thu thu]                 viet bang SQL tay
[{"ma_dg":"DG004","ho_ten":"Pham Thu Dung","tieu_de":"Co So Du Lieu Quan He","han_tra":"2026-08-22"},
 {"ma_dg":"DG010","ho_ten":"Ngo Thi Nga","tieu_de":"De Men Phieu Luu Ky","han_tra":"2026-08-26"}]
```

`/thong-ke` dùng `func.sum` để database cộng giúp, không kéo cả bảng về Python rồi `sum()`.
`/thong-ke/sach-muon-nhieu` dùng `LEFT JOIN` để sách chưa ai mượn vẫn hiện ra với `so_luot_muon: 0`.
`/thong-ke/qua-han` cố ý viết bằng SQL tay qua `text()` — có những câu ba bảng đọc ở dạng SQL
dễ hơn hẳn dạng ORM, và tham số vẫn truyền qua `:ten` chứ không nối chuỗi.

### 4. Nhập và xuất file

Thủ thư thật không ngồi gõ tay 500 đầu sách vào `/docs`. Họ có sẵn một file Excel.

```
GET  /nhap-xuat/sach.csv          tai toan bo danh muc ve
POST /nhap-xuat/sach.csv          tai mot file CSV len de nhap hang loat  [thu thu]
GET  /nhap-xuat/bao-cao.json      bao cao tong hop dang JSON
```

```
$ curl -O https://.../nhap-xuat/sach.csv
isbn,tieu_de,tac_gia,nam_xuat_ban,so_ban,so_ban_con
9786041234567,Doi Mua Bui,Duyen Anh,1992,3,3
9786041234574,So Do,Vu Trong Phung,1936,2,2
9786041234581,De Men Phieu Luu Ky,To Hoai,1941,5,4
...

$ curl -X POST -H "Authorization: Bearer $TOKEN" -F "file=@sach-moi.csv" .../nhap-xuat/sach.csv
{"da_them":2,"bo_qua_vi_trung_isbn":["9786041234567"]}
```

`app/nhap_xuat.py` chỉ làm việc với **chuỗi và list/dict** — không đụng tới FastAPI hay
database. Nhờ vậy `doc_sach_tu_csv()` test được thẳng, không cần dựng server.

Bốn chi tiết của việc đọc file người khác gửi, và dự án lo cả bốn:

| Tình huống | Xử lý |
|---|---|
| File không phải `.csv` | `422 Chi nhan file .csv` |
| File quá lớn | `413`, chặn ở 1 MB |
| File lưu bằng mã khác UTF-8 | `422 File phai luu bang ma UTF-8` |
| File Excel có BOM ở đầu | `decode("utf-8-sig")` tự bỏ |
| Thiếu cột bắt buộc | `422 File CSV thieu cot: isbn, tac_gia` |
| Một dòng trống hoặc thiếu dữ liệu | Bỏ qua dòng đó, các dòng khác vẫn nhập |
| Một dòng trùng ISBN | `rollback` dòng đó, báo lại trong `bo_qua_vi_trung_isbn` |

Nhập 100 dòng mà dòng 47 trùng ISBN thì 99 dòng kia vẫn vào. Đó là điểm khác giữa một
endpoint dùng được và một endpoint chỉ chạy khi dữ liệu sạch.

### 5. Quy tắc nghiệp vụ viết bằng OOP

`app/nghiep_vu.py` có hai họ lớp. Đây là chỗ OOP có ích thật, không phải cho có.

**`QuyTacMuon`** — lớp trừu tượng (`ABC`), mỗi điều kiện cho mượn là một lớp con:

```python
class QuyTacMuon(ABC):
    ly_do: str = "Khong dat dieu kien muon"

    @abstractmethod
    def dat(self, ngu_canh: NguCanhMuon) -> bool: ...

    def kiem_tra(self, ngu_canh: NguCanhMuon) -> None:
        if not self.dat(ngu_canh):
            raise HTTPException(status_code=409, detail=self.mo_ta(ngu_canh))


class ConBanDeMuon(QuyTacMuon):
    ly_do = "Sach da het ban de muon"

    def dat(self, ngu_canh: NguCanhMuon) -> bool:
        return ngu_canh.sach.so_ban_con > 0
```

`crud.muon_sach` không biết có bao nhiêu quy tắc, cũng không biết chúng làm gì:

```python
for quy_tac in QUY_TAC_CHO_MUON:
    quy_tac.kiem_tra(ngu_canh)
```

Thêm quy tắc mới = **thêm một lớp** rồi ghi tên nó vào danh sách. Không sửa dòng nào trong
`crud.py`. So với một hàm 40 dòng toàn `if ... raise` nối nhau.

**`ChinhSachPhat`** — cách tính tiền phạt, đổi được bằng cấu hình:

```python
>>> PhatTheoNgay(5000).tinh(10)      # moi ngay 5.000d
50000
>>> PhatBacThang(5000).tinh(10)      # 7 ngay dau 5.000d, tu ngay 8 gap doi
65000
>>> PhatBacThang(5000).tinh(-2)      # tra som khong duoc thuong
0
```

`CHINH_SACH_PHAT=bac_thang` trong `.env` là đổi cách tính. `crud.tra_sach` không đổi một chữ
— nó gọi `chinh_sach.tinh(so_ngay_tre)` và không quan tâm object đó thuộc lớp nào. Đó là
**đa hình**, và đây là lý do người ta dùng nó.

### 6. Danh sách quy tắc nghiệp vụ

Đây là phần làm nó khác một bài CRUD thường. Mọi quy tắc đều cấu hình được qua `.env`:

| Quy tắc | Vi phạm thì | Cấu hình |
|---|---|---|
| Sách hết bản thì không mượn được | `409 Sach da het ban de muon` | |
| Mỗi độc giả giữ tối đa 3 cuốn | `409 Moi doc gia chi duoc giu toi da 3 cuon` | `SO_SACH_TOI_DA` |
| Không mượn hai lần cùng một cuốn | `409 Doc gia dang muon cuon nay roi` | |
| Thẻ bị khoá thì không mượn được | `409 The doc gia dang bi khoa` | |
| Hạn trả 14 ngày kể từ ngày mượn | | `SO_NGAY_DUOC_MUON` |
| Trả trễ bị phạt 5.000đ mỗi ngày | tính vào `tien_phat` | `TIEN_PHAT_MOI_NGAY`, `CHINH_SACH_PHAT` |
| Phiếu đã trả thì không trả lại | `409 Phieu nay da tra roi` | |
| Sách đang có người mượn thì không xoá | `409 Sach dang duoc muon, khong xoa duoc` | |
| Không giảm `so_ban` xuống dưới số đang cho mượn | `409` | |

Mượn thì `so_ban_con` giảm 1, trả thì tăng 1 — hai việc nằm trong **cùng một transaction**,
nên không bao giờ có chuyện ghi phiếu xong mà quên trừ số bản.

### 7. Cấu trúc

```
du-an-mau/
├── app/
│   ├── main.py          lắp router, CORS, /health, /thong-ke
│   ├── config.py        đọc mọi cấu hình từ biến môi trường
│   ├── database.py      engine, SessionLocal, Base
│   ├── models.py        4 bảng: nguoi_dung, sach, doc_gia, phieu_muon
│   ├── schemas.py       JSON vào / ra
│   ├── crud.py          truy vấn + điều phối nghiệp vụ
│   ├── nghiep_vu.py     OOP — lớp trừu tượng quy tắc mượn, chính sách phạt
│   ├── nhap_xuat.py     đọc ghi file CSV và JSON
│   ├── deps.py          lay_db()
│   ├── auth.py          bcrypt, JWT, phân quyền
│   ├── seed.py          dữ liệu mẫu — 18 sách, 10 độc giả, 17 phiếu mượn
│   └── routers/         auth, sach, doc_gia, muon_tra, nhap_xuat
├── alembic/             migration — cấu trúc bảng
├── tests/test_api.py    13 test chạy trên database trong RAM
├── .env.example         mẫu cấu hình, chép thành .env
├── .python-version      ghim Python 3.13 cho Render
├── render.yaml          để deploy lên Render
└── requirements.txt     đã ghim version
```

### 8. Bản đồ kiến thức

Dự án này không có kiến thức mới. Nó là chỗ mọi thứ đã học gặp nhau — mở file tương ứng ra
là thấy lại đúng thứ mình từng làm:

| Học ở buổi | Trong dự án nằm ở đâu |
|---|---|
| Lập trình cơ bản: `if`, `for`, hàm, list/dict | `nhap_xuat.doc_sach_tu_csv`, `crud.thong_ke`, khắp nơi |
| Đọc ghi file văn bản | `nhap_xuat.luu_ra_file` — `open(..., encoding="utf-8")` |
| Đọc ghi CSV | `nhap_xuat.doc_sach_tu_csv`, `ghi_sach_ra_csv` — `csv.DictReader` / `DictWriter` |
| Đọc ghi JSON | `nhap_xuat.ghi_bao_cao_json` — `json.dumps` với `default=` cho `date` |
| OOP: lớp, kế thừa, đa hình, `ABC` | `app/nghiep_vu.py` — `QuyTacMuon` và `ChinhSachPhat` |
| OOP: `@dataclass`, `__repr__` | `NguCanhMuon`, `__repr__` trong mọi model |
| FastAPI, `/docs`, mã trạng thái | `app/main.py`, mọi router — 200/201/204/401/403/404/409/422 |
| Path & query parameter | `Path(gt=0)`, `Query(default=20, ge=1, le=100)` trong `routers/sach.py` |
| Pydantic — validate dữ liệu vào | `app/schemas.py`: `Field(pattern=r"^DG\d{3,}$")`, `EmailStr`, `ge`/`le` |
| CRUD đầy đủ, `exclude_unset` | `crud.sua_sach`, `crud.sua_doc_gia` |
| SQL: `JOIN`, `GROUP BY`, `COUNT` | `crud.sach_muon_nhieu`, `crud.doc_gia_qua_han` (SQL tay qua `text()`) |
| SQLAlchemy — model, session | `app/models.py`, `app/database.py` |
| Migration bằng Alembic | `alembic/versions/`, lệnh khởi động có `alembic upgrade head` |
| Quan hệ 1-n, `cascade` | `Sach.phieu_muon`, `DocGia.phieu_muon`, `PhieuMuon.sach` |
| Transaction, `rollback`, `409` | `crud.tao_sach`, `crud.muon_sach` — trừ `so_ban_con` cùng transaction với ghi phiếu |
| `selectinload` chống N+1 | `crud.liet_ke_phieu` |
| Dependency injection | `app/deps.py`, `Depends(lay_db)` ở mọi endpoint |
| `APIRouter`, cấu trúc `app/` | `app/routers/` — 4 router |
| JWT, bcrypt, 401 vs 403 | `app/auth.py`, `routers/auth.py`, `dependencies=[Depends(chi_thu_thu)]` |
| Cấu hình & deploy | `app/config.py`, `.env.example`, `render.yaml` |
| Kiểm thử | `tests/test_api.py` — `dependency_overrides` + SQLite trong RAM |

Thứ **duy nhất** dự án có mà chưa buổi nào dạy là các quy tắc nghiệp vụ ở bảng trên. Đó cũng
là phần bạn phải tự nghĩ ra khi làm đề tài của mình.

### 9. Cấu hình

Mọi giá trị trong `app/config.py` đọc được từ biến môi trường. Tên biến viết HOA, trùng tên
thuộc tính.

| Biến | Mặc định | Ý nghĩa |
|---|---|---|
| `CHUOI_KET_NOI` | `sqlite:///./thu_vien.db` | Đường tới database |
| `KHOA_BI_MAT` | *(chuỗi nhắc đổi)* | Khoá ký JWT — **bắt buộc đổi** |
| `SO_PHUT_HET_HAN` | `30` | Hạn của token |
| `NGUON_CHO_PHEP` | `*` | CORS, ngăn nhau bằng dấu phẩy |
| `TIEN_PHAT_MOI_NGAY` | `5000` | Tiền phạt trả trễ (đồng) |
| `CHINH_SACH_PHAT` | `theo_ngay` | `theo_ngay` hoặc `bac_thang` |
| `SO_NGAY_DUOC_MUON` | `14` | Hạn trả |
| `SO_SACH_TOI_DA` | `3` | Số cuốn một người được giữ |
| `TAO_DU_LIEU_MAU` | `true` | Nạp sách và tài khoản mẫu. Production thật thì đặt `false` |

**File `.env` không bao giờ được commit.** `.gitignore` đã chặn sẵn.

### 10. Chạy test

```bash
pip install -r requirements-dev.txt
pytest -q
```

```
12 passed
```

Test chạy trên `sqlite://` trong RAM qua `dependency_overrides`, nên không đụng tới
`thu_vien.db`.

### 11. Đổi database

Không sửa dòng code nào, chỉ đổi một biến môi trường:

```
CHUOI_KET_NOI=postgresql+psycopg://user:matkhau@host:5432/thu_vien
```

`app/database.py` có hàm `chuan_hoa()` xử lý một chi tiết dễ mất thời gian: Render cấp chuỗi
bắt đầu bằng `postgres://`, mà SQLAlchemy 2.0 chỉ hiểu `postgresql://`. Bỏ hàm đó đi thì
deploy lỗi `NoSuchModuleError`.

### 12. Ghi chú kỹ thuật

`tien_phat` dùng `Integer` vì đơn vị là đồng, không có phần lẻ. Tiền có phần lẻ (USD, EUR)
thì phải dùng `Numeric`, **không bao giờ dùng `Float`**.

`pool_pre_ping=True` trong `create_engine`: nền tảng miễn phí hay ngắt kết nối database đang
rảnh. Tham số này kiểm tra kết nối trước khi dùng, và mở lại nếu nó đã chết.

`Base.metadata.create_all()` **không** được gọi ở đâu cả. Cấu trúc bảng do Alembic quản, một
mình. Chạy `alembic upgrade head` trước khi khởi động app.

Dự án **không dùng Docker**. Render chạy Python trực tiếp, nên `requirements.txt` và
`startCommand` là đủ.
