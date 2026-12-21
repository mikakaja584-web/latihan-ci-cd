# Latihan CI/CD

Repository ini merupakan latihan implementasi Continuous Integration (CI) menggunakan Python dan GitHub Actions.

## 1. Menjalankan Lint dan Test Secara Lokal

Pastikan Python dan seluruh dependencies sudah terinstal.

Install dependencies:

```bash
pip install -r requirements.txt
```

### Linting dengan Ruff

```bash
ruff check .
```

### Format Checking dengan Black

```bash
black --check .
```

### Menjalankan Unit Test

```bash
pytest
```

### Menjalankan Test dengan Coverage

```bash
pytest --cov=. --cov-fail-under=80
```

## 2. Ringkasan Pipeline CI

Pipeline CI dijalankan secara otomatis menggunakan GitHub Actions ketika terjadi push atau pull request ke branch `main`.

Tahapan pipeline:

1. Checkout repository menggunakan `actions/checkout`.
2. Setup Python menggunakan `actions/setup-python`.
3. Install dependencies dari `requirements.txt`.
4. Menjalankan linting menggunakan Ruff.
5. Memeriksa format kode menggunakan Black.
6. Menjalankan unit test menggunakan Pytest.
7. Memeriksa code coverage menggunakan Pytest-Cov.

Pipeline dinyatakan berhasil apabila seluruh tahapan pengujian lolos.

## 3. Coverage Threshold

Minimum code coverage yang ditetapkan adalah **80%**.

Pengujian menggunakan perintah:

```bash
pytest --cov=. --cov-fail-under=80
```

Jika coverage berada di bawah 80%, pengujian akan dinyatakan gagal.

### Hasil Pengujian

- Total test: 2 passed
- Minimum coverage: 80%
- Actual coverage: 100%

Dengan demikian, project telah memenuhi ketentuan coverage yang ditetapkan.
