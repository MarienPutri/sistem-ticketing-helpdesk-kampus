# Contribution Guidelines

## Definition of Done (DoD)

Setiap fitur pada Sistem Ticketing Helpdesk Kampus dinyatakan selesai apabila memenuhi kriteria berikut:

- [ ] Fitur sesuai dengan user story dan acceptance criteria.
- [ ] Kode telah melalui code review.
- [ ] Pull request telah disetujui oleh reviewer.
- [ ] Unit testing berhasil dengan target code coverage minimal 80%.
- [ ] Functional testing berhasil.
- [ ] Tidak terdapat bug dengan tingkat critical atau high.
- [ ] Validasi input dan hak akses berjalan dengan baik.
- [ ] Dokumentasi fitur telah diperbarui.
- [ ] Fitur siap diintegrasikan ke branch main.

## Code Review

- Developer membuat branch untuk setiap fitur.
- Perubahan kode diajukan melalui pull request.
- Reviewer memeriksa fungsi, kualitas kode, dan keamanan.
- Temuan review diperbaiki sebelum proses merge.

## Quality Gates

Pull request hanya dapat digabungkan apabila seluruh kriteria Definition of Done telah terpenuhi dan pengujian berhasil.

## Bug Handling

Setiap bug dicatat melalui GitHub Issues dengan informasi:
- Judul bug
- Deskripsi masalah
- Langkah reproduksi
- Tingkat keparahan
- Status perbaikan
