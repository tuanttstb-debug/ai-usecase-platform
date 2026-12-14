# PROJECT STATE

**2026-12-14 — KPI: loại diepbtn + quynhnny khỏi theo dõi (CV chỉ còn teamlead tutv3, PTKD MN chỉ còn quynhvn6).** Danh sách `KPI_EXCLUDE_USERS` (Config.gs) → engine bỏ khỏi mọi bảng KPI + `isChampionForTeam_` thu quyền teamlead; User_Master giữ nguyên. **Chờ [TT] redeploy GAS** (3 file). Hub D128.

---

**2026-11-03 — UI/UX v2 ĐỢT 2–4 (anh duyệt đợt 1 → làm gộp phần còn lại). HOÀN TẤT nâng cấp 12 trang. Chỉ giao diện, không đổi GAS.**
Khung trang `.app-container.view-wrap` (1200/960) thay style inline · bỏ padding chồng (Trang chủ, Cập nhật US, Leaderboard, Đăng ký) · bảng chỉ-đọc ≥5 cột tự thành THẺ trên điện thoại ≤640px (`shell.js` MutationObserver gắn `.is-stacked` + `data-label`; `data-no-stack` để tắt) · thẻ KPI gọn (biểu tượng trái) · emoji → Font Awesome (tiêu đề Leaderboard, Copy, tái dùng, chuỗi tuần, toast, ⏳) · huy chương top 3 `.rank-medal` · màu viết cứng trong JS → bảng v4 (Submitted = xanh, Xuất sắc = tím `#6D28D9`) · Chart.js theo phông/màu token · `.form-input` (trước không có CSS) = `.form-control` + mũi tên select · sửa lỗi cũ: nút lồng nút ở ô chọn use case (Cập nhật US) làm mũi tên rơi khỏi ô · dọn 83 rule CSS chết (admin-gate, score-ring/preview/bar, cat-card, portal-header, app-header, skeleton) · banner v4 đầu 5 tài liệu thiết kế cũ. Cache `?v=20261103d`. Playwright 176/176 · soát 20 màn × 2 khổ (1366 + 390) với dữ liệu mock + dump thật: 0 tràn ngang, 0 emoji, 0 chữ < 12px, 0 lỗi JS · dark mode soát 3 màn.

---

**2026-11-03 — UI/UX v2 ĐỢT 1/4 (nền + khung) — chuẩn AIOS design-system v2, profile P1. Chỉ giao diện, không đổi GAS.**
Gu mới (`design-system/ai-use-case-platform/MASTER.md` + `PHUONG_AN_VA_KE_HOACH.md`): xanh dương `#1D4ED8` + slate, hổ phách chỉ để nhấn, phông **Fira Sans/Fira Code** (có tiếng Việt — DM Sans cũ không có), chữ thân 14px, sidebar SÁNG thu gọn được (desktop, nhớ theo máy `aius_sidebar_collapsed`) / trượt ngang ≤1024px. `variables.css` viết lại, GIỮ tên biến cũ (phương án B — không đổi class). Nút chính = xanh (bỏ cam). Tab cuộn trong khung riêng · bảng cuộn trong chính bảng ≤768px · nút/ô nhập ≥40px trên điện thoại · chữ <12px → 12px · mã tím viết cứng trong CSS → token · login/đổi mật khẩu nền sáng, emoji → SVG · cache `?v=20261103a`. Playwright 176/176 (trừ zz-capture). Ảnh mock 1366 + 390: 0 tràn ngang.
**Còn:** đợt 2 (Trang chủ · Bài tập & Học tập · KPI của tôi · Chấm bài · KPI từng người) → đợt 3 (use case) → đợt 4 (báo cáo + màu dữ liệu JS còn tím + dọn CSS) — mỗi đợt chờ anh check LIVE.

---

**2026-11-03 — Fix `_nextScoreId_` đọc đúng cột ID (Claim_ID · Reuse_ID · Self_ID — trước luôn ra -0001) + `_memberInfo_` lấy họ tên khi gọi route không token. Test 180/180. LIVE: GAS đã redeploy, test claim ra SC-0005 + đúng họ tên (đã dọn).**

---

**2026-10-09 — KPI cá nhân + teamlead TỰ TÍNH theo khung D70 (hub AIUS-001: tạm áp dụng bản trình 06/10 — D62/D65/D67/D68/D69). 5 CR gom 1 đợt. CHƯA COMMIT · CHƯA REDEPLOY GAS (chờ [TT]).**
Engine thuần mới `KpiEngineH2.gs` (1 nguồn, test Node được) · member 40/30/15/15, từng chỉ tiêu + tổng trần 120, đạt ≥70 · **mọi role active** có KPI cá nhân · teamlead **40/30/20/10** (T2 mẫu số = toàn bộ member active của team · T3 OKR việc lớn · T4 R&D từ tab `RD_BAO_CAO`).
- **CR-A** bài nộp +4 ô (giờ trước/sau · kiểm chứng AI · mẫu dùng lại · gắn hạng mục việc lớn) + **chọn tuần** (nộp bù, chặn tuần tương lai) · route `exercise-review` teamlead chấm Đạt/Chưa đạt từng bài (≥3/4 tiêu chí, không tự chấm) · M2 = số tuần **40–52** có bài Đạt × 10% (anh chốt 09/10). Bài cũ thiếu ô → nút "Bổ sung"; chủ bài sửa bài đã chấm → về Chờ chấm.
- **CR-B** M3 đếm thẳng `HOC_TAP_KHOA` (Hoàn thành + link chứng chỉ, trả phí ×2) — bỏ ô tự khai; khóa xong thiếu link hiện nhắc "chưa tính KPI".
- **CR-C** 2 tab mới `VIEC_LON_SO` (trước → mục tiêu khát vọng → thực tế) + `VIEC_LON_PHAN_CONG` (hạng mục, hạn, tiêu chí, nghiệm thu) · routes `big-task-kr-save` / `big-task-assign-save` · tab Việc lớn có "Chi tiết" (teamlead team đó/admin sửa) · M1 = 50% OKR team + 50% hạng mục đạt đúng hạn.
- **CR-D** `getKpiLeaderboard_`/`getMemberKpiPreview_` viết lại; màn "KPI của tôi" (thay Tự chấm), "KPI từng người" (chỉ còn nhập mốc chậm), "Chấm bài & lan tỏa", Leaderboard T1–T4 /120.
- **CR-E** M4: khai lan tỏa chọn loại (Clinic · bản tin · ≥3 người dùng lại) → 0/100/120.
Test ví dụ email: A = 92% đạt · B = 40% không đạt (`tests/18`). Playwright 156/156 (+zz-capture 4 = 160). Cache-bust `?v=20261009a`.
**Còn treo:** [TT] dán 8 file GAS + redeploy + `setupKpiD70Sheets()` · nhập `RD_BAO_CAO` · teamlead nhập số đo/phân công · nghiệm thu live.

---

**2026-10-02 — Khóa học: nút "Hoàn thành/Hoàn tác" + Link chứng chỉ (vá lỗi hoàn thành trước hạn không chuyển trạng thái) + 3 vá cùng kiểu. LIVE, GAS đã redeploy, test live 10/10.**
`e5c9ea7` · route `learning-course-complete` · `updateLearningCourse_` không còn ép "Đã đăng ký" · Status trim/NFC · `stage_changed` boolean · Tự chấm tháng giờ VN. Playwright 140/140. Live: 31 khóa, 0 hoàn thành (chờ member bấm).
**Còn treo:** CR-3 phần KPI3 chỉ đọc · khoảng trống tracking KPI theo hub `RA_SOAT_TRACKING_KPI_AIUS_20261002.md` (KPI2 tự đếm tuần, T-KPI-2 mẫu số, mọi role có KPI cá nhân, cột số VIEC_LON, 40/30/20/10 sau GĐ duyệt).

---

**2026-10-01 — Màn "Bài tập & Học tập" (gộp Bài tập AI + Kế hoạch học tập) + menu mới. LIVE, GAS đã redeploy, test live PASS.**
Hub AIUS-001 D53 (5 nhóm mục tiêu của GĐTT): 1 màn `#learning-plan` 5 tab — **Bài tập tuần** (kế hoạch không bắt buộc → "Nộp bài" = Bài tập AI gắn `Week` ISO, tự đánh dấu tuần "Đã nộp") · **Khóa học** (tên, nơi học, trả phí, hạn học xong) · **Thư viện bài tập** (danh sách Bài tập AI cũ; `#ai-exercise` → `#learning-plan/library`) · **Theo dõi** (ô số + thành viên × tuần + khóa theo hạn, ai cũng xem) · **Việc lớn** (chỉ đọc). GAS mới `LearningPlanService.gs` (routes `learning-list/register/week-plan/course-add/update/delete`), `exercise-create` ghi `Week`. **Dữ liệu ở bảng tính** (KHÔNG trong repo — có User ID nhân sự): tab `HOC_TAP_DANG_KY` · `HOC_TAP_KHOA` · `BAI_TAP_TUAN` · `VIEC_LON` (cột TEXT, PM/teamlead sửa tay) + cột `AI_EXERCISE.Week`; nạp ban đầu từ email `[AI-5NHOM]` qua connector Google Sheets (hub). Menu: **Việc của tôi / Quản lý (ẩn với member) / Tra cứu** — `shell.js` ẩn mọi `[data-roles]` trong sidebar.
⚠ Bảng tính đặt múi giờ **America/Los_Angeles**: GAS ghi chuỗi ngày vẫn bị Sheets đổi thành Date → ghi kèm dấu `'`, ô Date đọc theo `getSpreadsheetTimeZone()` (`084956d`).
**Còn treo:** đợt 2 (khóa "Hoàn thành" + chứng chỉ → KPI3 Tự chấm tự tính) · seed +4 US team Số · dọn `[TEST]` cũ · Hội đồng chấm `AuthTokenService.gs` còn QuynhNNY.

---

**2026-09-21 — CR Kế hoạch T9–T12 ở panel chấm điểm "Hàng đợi Review" + TRUY GỐC "DB không lưu Action Plan" → [TT] đã fix cột (101→105). Thuần FE + tiện ích GAS chạy-tay.**
CR: teamlead khi chấm US ở "Hàng đợi Review" cần thấy đầy đủ "Kế hoạch hành động theo tháng (T9–T12)". Đã thêm mục render vào `uc-detail-view.js` (dùng chung review-queue + dashboard) + `opts.planPlaceholder` để panel chấm điểm LUÔN hiện mục này (ghi "chưa có kế hoạch" khi trống). **Kiểm tra LIVE (gọi route đọc GAS)** phát hiện gốc thật: sheet `MASTER_DATA` **thiếu hẳn 4 cột `Action_Plan_M09..M12`** (102 cột = 106 chuẩn − 4) → Kế hoạch nhập vào bị ghi hụt = "DB không lưu"; panel trống vì không có dữ liệu (code render đúng). Nhân–quả: BUG-1 (18/09) khôi phục header copy từ tab `Data H1` (chưa có 4 cột 12/09) làm rớt cột; `createUseCase_`/`submitWeeklyUpdate_` KHÔNG tự `ensureSheetColumns_(MASTER)` nên cột không quay lại. **Fix:** MỚI `FixMasterHeaders.gs::ensureMasterActionPlanColumns()` (standalone, append 4 cột thiếu ở cuối, idempotent, không đụng data) — **[TT] đã chạy trong Editor → MASTER_DATA 101→105 cột (verify live 4 cột đã có).** Không redeploy Web App. Playwright **127/127**. Cache-bust `?v=20260921b`. Commits `1c97c62` + `b52bf22` ĐÃ PUSH origin/main.
**Còn treo (việc [TT]):** (a) đăng ký/cập nhật 1 US test → xác nhận Kế hoạch lưu & panel hiện; (b) **US cũ trống kế hoạch** (dữ liệu đã rớt lúc nhập) → chủ US nhập lại qua "Cập nhật US"; (c) 🟠 redeploy GAS dồn CR (để `listUseCases_` +4 field action_plan hiện ở render lần đầu có hiệu lực + ExerciseService/SelfScoreService/mapper H1/3 CR từ các phiên trước).

---

**2026-09-18 — ĐÓNG BUG-1 + REVIEW WF/US Team Số (nhóm 4) + seed +4 US generic. ⚠️ Còn treo: [TT] chạy seed + redeploy GAS.**
[TT] khôi phục hàng header sheet `MASTER_DATA` live bằng cách copy header cũ từ tab `Data H1` (đang đúng) → hết rỗng cột định danh; Đăng ký / Cập nhật US / My Cases / Dashboard / Leaderboard hoạt động lại. Lỗi **dữ liệu/sheet**, không đụng code. Tiện ích dựng cho việc này `assets/gas-backend/FixMasterHeaders.gs` (standalone dry-run→fix→restore) **giữ lại** làm công cụ bảo trì.
**Review WF/US Team Số:** pull LIVE catalog (route `workflow-list`, HTTP 200) → nhóm 4 = **7 WF / 21 US active** (khớp seed). Chốt hướng: **giữ 7 WF role-specific, US generic** (không neo SP) để team khác tái dùng + đóng Agent; **không đụng lớp common nhóm 1**. Verdict **GIỮ cả 7 WF**; bổ sung **4 US generic** (WF1 requirement→User Story · WF3 RTM · WF4 sổ rủi ro–issue · WF6 approval-readiness) qua file seed idempotent **standalone** MỚI `assets/gas-backend/WorkflowSeedTeamSoAdd.gs` ([TT] chạy `dryRunSeedTeamSoAddUS()`→`seedTeamSoAddUS()` trong Editor, không redeploy).
**Còn treo (việc [TT]):** (a) chạy seed 4 US; (b) redeploy GAS dồn nhiều CR — `ExerciseService.gs` (BUG-2 + Bài tập AI), file MỚI `SelfScoreService.gs` (Tự chấm/Duyệt KPI), mapper H1, 3 CR đăng ký tối giản/Cập nhật US/US H1.

---

**2026-09-15 — TEST LIVE toàn bộ tính năng mới (tuantt4/Admin) + VÁ BUG-2 (ExerciseService). ⚠️ 1 BLOCKER dữ liệu ([TT]).**
Test live production (FE `?v=20260914`, GAS ĐÃ redeploy) 14 case. **PASS:** US H1 (297 US + lọc + modal), Bài tập AI (đăng bài + uiConfirm xóa), Tự chấm KPI (74/100 tự tính + Nộp token-auth), Duyệt chấm điểm (Approve end-to-end), UI/UX (FA + Component Contract); Đăng ký CR1 PASS UI/API. **BUG-1 (🔴 CHẶN, lỗi DỮ LIỆU/sheet — KHÔNG phải code):** `action=list` MASTER_DATA trả 19 record **rỗng toàn cột định danh** → picker "Cập nhật US" trống + Đăng ký/My Cases/Dashboard/Leaderboard hỏng. Đối chứng: cùng `readSheetAsObjects_`, sheet `Data H1`→297 record đủ ⇒ gốc ở **header sheet MASTER_DATA live không khớp `Config.gs` HEADERS** ([TT] sửa trên spreadsheet). **BUG-2 (🟠 CODE, đã vá):** xóa Bài tập AI không hiệu lực do Sheets ép chuỗi 'FALSE'→boolean; vá `ExerciseService.gs:57` (filter `.toUpperCase()`+boolean) — **cần [TT] redeploy GAS**. Test-case log: `docs/TEST_LIVE_20260915.md`. Blocker: BUG-1 (việc [TT]).

---

**2026-09-14 #2 — VIẾT LẠI HDSD theo luồng mới + hình minh họa cập nhật. Thuần tài liệu.**
Viết lại `HDSD_H2_2026_Teamlead_NhanSu.docx` phản ánh luồng 2026-09: đăng ký US **tối giản 1 bước** (Workflow→US + Action Plan T9–T12) · **"Cập nhật US"** (thay "Cập nhật tuần") · **US H1** (tra cứu chỉ đọc + lọc + modal chi tiết) · **Bài tập AI** · **Tự chấm KPI** (member KPI2/KPI3 + khai lan tỏa KPI4) → **Teamlead Duyệt chấm điểm**; cập nhật bảng công thức KPI (KPI-2/3 member tự chấm→teamlead duyệt, KPI-4 khai/duyệt HOẶC auto reuse≥3) + FAQ. **Cập nhật bộ chụp ảnh** `tests/zz-capture-h2-guide.spec.js` (thêm mock action `h1-list`/`exercise-list`/`self-score-mine`/`self-score-pending`/`sharing-claim-list`; điều hướng SPA qua hash) → **15 ảnh mới** (`screenshots/h2/`, tên hư cấu, ảnh phản ánh UI mới: icon FA + search-box + badge token). Dựng qua `build_h2_guide.py` (giữ engine, đổi nội dung + tên ảnh). Verify: capture spec 4/4 PASS; docx re-parse 15 ảnh nhúng. File tracked: docx + build script + spec (ảnh png gitignore vì đã nhúng). Blocker: không.

---

**2026-09-14 — RÀ SOÁT UI/UX + ĐỒNG NHẤT các màn CR (US H1 · Bài tập AI · Tự chấm/Duyệt KPI). Thuần FE, KHÔNG redeploy GAS. Playwright 124/124. Cache-bust `?v=20260914`.**
Rà theo concept SHTD + hệ component sẵn có của AIUS → 10 phát hiện đồng nhất, đã sửa (chi tiết `docs/UIUX_AUDIT_20260914.md`). Nổi bật: **(1)** class nút sai `btn--sm`/`btn--ghost` (BEM 2 gạch, không định nghĩa → nút vô hiệu) → quy về canon `.btn-sm`/`.btn-ghost`. **(2)** search view mới về component `.search-box`+`.search-input`+icon (thay `.form-input` trơ). **(3)** modal US H1 về chuẩn `.modal-overlay/.modal-card--wide/.modal-close` (bỏ overlay tự chế). **(4)** badge trạng thái self-score dùng `.badge-*` token (thay hardcode hex → hết hỏng dark mode). **(5)** nút Duyệt/Từ chối dùng `.btn-success`/`.btn-ghost` (bỏ inline bg). **(6)** MỚI `assets/js/ui-confirm.js` (`uiConfirm()` Promise, modal chuẩn) → xóa Bài tập AI có xác nhận. **(7)** MỚI `.list-empty`/`.list-loading`/`.table-wrap` (components.css) dùng chung cho empty/loading/bảng. **(8)** bảng US H1 dùng `.data-table` (giữ hook `.h1-table`). **(9)** nạp **Font Awesome 6** (khớp SHTD) → icon hành động dùng FA thay emoji. **(10)** guard rò rỉ keydown us-h1. **Rule chưng ra lưu hub:** `AIOS/04_Knowledge/references/REF-UIUX-COMPONENT-CONTRACT.md` (6 quy ước + checklist review màn mới). File chạm: `index.html` · MỚI `assets/js/ui-confirm.js` · `assets/css/components.css` · `assets/js/{ai-exercise,self-score,us-h1}.js` · `tests/13-us-h1.spec.js`. **⚠️ Không cần redeploy GAS** (thuần FE); [TT] hard-refresh `?v=20260914`. **Lưu ý:** FA qua CDN cdnjs (không SRI).

---

**2026-09-12 #3 — CR Chấm điểm cá nhân (member tự chấm→teamlead duyệt) + Lan tỏa AI riêng + polish nhãn "Cập nhật US". ⚠️ [TT] REDEPLOY GAS (file mới SelfScoreService.gs).**
Mô hình **Phương án B (KHÔNG đụng engine KPI)**: member ghi sheet staging → teamlead Approve → backend CHỐT sang PERSONAL_SCORE / set Sharing_Achieved (engine `_memberKpiFor_` đọc như cũ → điểm chỉ tính KPI sau Approved). MỚI sheet `PERSONAL_SELF` (M2 4 tiêu chí member tự chấm 0–10 + M3 số khóa thường/trả phí + Evidence_M2/M3 + Status Draft/Submitted/Approved/Rejected) + `SHARING_CLAIM` (lan tỏa: mô tả+Evidence+Status). MỚI `assets/gas-backend/SelfScoreService.gs` (submit/get/pending/review self-score + submit/list/review sharing-claim; auth: chính chủ nộp, teamlead-của-team/admin duyệt; reject bắt buộc lý do; Approved→khóa sửa) + 7 route `self-score-*`/`sharing-claim-*`. FE: MỚI `assets/js/self-score.js` + 2 view — **"Tự chấm KPI"** (member: KPI2 tự chấm 0–10 + KPI3 số khóa + KPI4 khai lan tỏa, xem trạng thái duyệt) + **"Duyệt chấm điểm"** (teamlead/admin: hàng chờ self-score + lan tỏa → Approve/Reject). Quy tắc chốt: review=approve/reject, 1 lần/tháng dương lịch (sửa trước duyệt, khóa sau Approved), lan tỏa **bổ sung song song** auto UC_REUSE≥3, giữ màn teamlead chấm trực tiếp cũ song song, bằng chứng tách theo KPI2/KPI3/KPI4. **Polish:** nhãn "Cập nhật tuần"→"Cập nhật US" (menu/home card/router title/helper); +card home US H1 & Bài tập AI. **Verify:** Playwright **124/124 PASS** (mock). Cache-bust `?v=20260912c`. **⚠️ [TT]:** redeploy GAS — thêm **file mới `SelfScoreService.gs`** + `Config.gs`/`Code.gs` (2 sheet tự tạo khi dùng lần đầu). Plan+quyết định: `docs/PLAN_SCORING_CR_20260912.md`.
> **Ghi chú từ test live (agent):** CR đăng ký tối giản & US H1 PASS trên production. **CR2 "Cập nhật US" danh sách trống = lỗi phía live** (`action=list` trả bản ghi thiếu cột định danh — code repo `listUseCases_` nguyên vẹn, `ensureSheetColumns_` an toàn) → [TT] kiểm header sheet MASTER_DATA + dán lại trọn AdminService.gs khi deploy. CR4 exercise-list thực tế OK (data:[]), dòng đỏ chỉ do GAS cold-start timeout.

---

**2026-09-12 #2 — Tính năng "Bài tập AI" + nâng cấp view US H1 (xem chi tiết + lọc theo trường chung). ⚠️ [TT] REDEPLOY GAS.**
**Bài tập AI:** chia sẻ thao tác AI nhỏ (chưa đủ thành US), KHÔNG tính KPI. Sheet mới `AI_EXERCISE` (`SHEETS.AI_EXERCISE`, headers: Exercise_ID/Title/Description/Prompt/Demo_Link/Owner_*/Team/Created/Updated/Active). GAS `ExerciseService.gs` (list/create/update/delete — xóa mềm Active=FALSE; sửa/xóa = chủ bài hoặc admin) + routes `exercise-list/create/update/delete`. FE `assets/js/ai-exercise.js` + menu "Bài tập AI": 1 trang gộp form đăng (Tiêu đề* + Mô tả + Prompt* + Link demo ổ chung) + tra cứu (tìm kiếm) + xem prompt/copy inline + Sửa/Xóa bài của mình. Nhịp "1 bài/tuần" = khuyến khích (chỉ hiện "tuần này bạn đã đăng X bài", KHÔNG chặn). Demo = link ổ chung (không upload file). **US H1 nâng cấp:** mapper `listUseCasesH1_` trả thêm field nội dung (pain/process/flow/prompt_*/when/usage/business_category); FE `us-h1.js` thêm **modal xem chi tiết** (bấm dòng) + **bộ lọc Team/Workflow/Stage** + mở rộng tìm kiếm (id/tên/team/owner/workflow/stage/status/pain/mô tả). **Verify:** Playwright **120/120 PASS** (mock). **⚠️ [TT]:** redeploy GAS (thêm ExerciseService + routes + mapper H1 mở rộng); sheet `AI_EXERCISE` tự tạo khi đăng bài đầu (ensureSheetColumns_). Hard-refresh `?v=20260912b`.

---

**2026-09-12 — 3 CR: (1) Đăng ký US TỐI GIẢN + (2) "Cập nhật US" thay "Cập nhật tuần" + (3) View "US H1" chỉ đọc. ⚠️ [TT] REDEPLOY GAS + tạo/kiểm sheet `Data H1`.**
Bộ 3 CR liên đới trên spoke `ai-usecase-platform` (FE + GAS). **CR1 — Đăng ký tối giản:** form còn **1 bước** = chọn Workflow → Use Case → 4 ô **Action Plan T9–T12** (bắt buộc ≥1 tháng). Bỏ hẳn painpoint/quy trình/đối tượng/mục tiêu kỳ vọng + toàn bộ bước prompt/demo/hướng dẫn + **Stage** khỏi đăng ký (US mới GAS gán mặc định `S1 - Idea`). Thêm 4 cột `Action_Plan_M09..M12` (cuối HEADERS, self-heal). `REQUIRED_FIELDS_CREATE`: bỏ `Pain_Point/Current_Process/Flow_Description`, thêm `Workflow`. **CR2 — "Cập nhật US" (đổi từ "Cập nhật tuần"):** màn weekly-update thành editor US — Prompt/Luồng AI (accordion mở sẵn = nội dung chính) + Demo + **4 ô Action Plan** + số liệu + % tiến độ; ghi chú KHÔNG còn bắt buộc; **bỏ luồng nâng Stage/checklist** (stageSection giữ trong DOM nhưng luôn ẩn — [[TECH_DEBT]] dead-DOM). GAS `submitWeeklyUpdate_` ghi thêm Action Plan + Demo (nội dung, ghi ngay). **CR3 — View "US H1" (chỉ đọc):** menu mới "US H1" + route GAS `h1-list` đọc sheet `SHEETS.MASTER_H1='Data H1'` (cột giống MASTER_DATA) qua `listUseCasesH1_()`; bảng read-only (Mã·Tên·Team·Owner·Workflow·Stage·Kế hoạch) + tìm kiếm, TÁCH khỏi KPI/leaderboard/chấm điểm H2. **Verify:** Playwright **114/114 PASS** (mock GAS; weekly-update viết lại mock hết flaky + không ghi prod). **⚠️ [TT]:** (a) **redeploy GAS** (Config+UseCaseService+AdminService+Code) — CR1 sẽ LỖI trên GAS cũ (còn require Pain_Point); (b) đảm bảo tab `Data H1` tồn tại (cột giống MASTER_DATA); (c) hard-refresh `?v=20260912a`.

---

**2026-09-11 — Seed WORKFLOW_CATALOG PTKD & QLDM (+33 US / 7 workflow) từ Excel. ⚠️ [TT] chạy `seedWorkflowCatalogPTKD()` trong Editor.**
Chương trình Bình dân hóa AI (AIUS-001) quản trị tại hub AIOS. Nạp US/WF mới PTKD & QLDM vào catalog droplist đăng ký UC từ Excel (sheet "PO - PTKD"). MỚI `assets/gas-backend/WorkflowSeedDataPTKD.gs` (idempotent, dedup Nhom|Workflow|UseCase bất biến khoảng trắng + dryRun). Ánh xạ 3 nhóm canonical khớp `Config.gs TEAM_GROUP_SEED`; **QLDM chia sẻ nhóm "3. Workflow PTKD & QLDM" với PTKD MB/MN** (đã có trong TEAM_GROUP_MAP live). Pre-check read-only 109 dòng live → **+33 US** (PO +0 · chung +2 · PTKD&QLDM +31). **KHÔNG cần redeploy Web App** — chỉ ghi sheet; [TT] dán file vào Editor → dryRun (xác nhận 33) → seed → hard-refresh. Không đụng code FE/GAS route nào khác.

---

**2026-09-09 #3 — Dọn dead code (xóa archive/h1) + TÍNH NĂNG Backup chéo team 2 CHIỀU (sheet `BackupTeam`). ⚠️ [TT] redeploy GAS + chạy `setupBackupTeamSheet()`.**
Sau khi SPA + gỡ duyệt US live (smoke OK): (1) **Dọn** — xóa `archive/h1/` (mô hình H1 nghỉ, git giữ history) + gỡ dead code duyệt US sót (`renderRejectedCard`/`REJECTED_PREVIEW`/`_rejectedList`). (2) **Backup chéo team 2 CHIỀU** (anh: Tutv3/CV2 ↔ lead CV1 backup hộ NHAU) — chốt **sheet `BackupTeam` RIÊNG trên SPREADSHEET AIUS** (KHÔNG chèn cột vào User_Master của SHTD; đúng chuẩn dự án `SHEETS.BACKUP_TEAM`+`getOrCreateSheet_`). *(Lần đầu em lỡ đặt trên spreadsheet SHTD qua openById — anh nhắc, đã sửa về spreadsheet AIUS + dời hàm từ AuthTokenService→AdminService cho đúng miền.)* **Schema pair: `Teamlead_A|Team_A|Teamlead_B|Team_B|Active|Note|Updated_At` — 1 DÒNG = 1 cặp backup 2 chiều** (A chấm được Team_B ∧ B chấm được Team_A, khi Active=TRUE). GAS `AdminService`: MỚI `getBackupTeamsFor_(username)` (đọc sheet AIUS, 2 chiều) + `setupBackupTeamSheet()` (chuẩn: `getOrCreateSheet_` + header tím/freeze + dòng ví dụ Active=FALSE); `AuthTokenService.authLogin_` trả `backup_teams` (gọi global cross-file). GAS `isChampionForTeam_` (gate submit `ScoringServiceH2:399`): team mình OR ∈ getBackupTeamsFor_. FE `auth.js` (persist session) + `personal-score.js` (filter + nhãn "backup"). **Verify:** FE — teamlead CV2 backup CV1 thấy member CV1(nhãn backup)+CV2, KHÔNG CV3; test 09 4/4; syntax GAS 3 file OK; 0 orphan. **⚠️ [TT]:** redeploy GAS (Config+AdminService+AuthTokenService) → chạy **`setupBackupTeamSheet()`** 1 lần (tạo sheet **BackupTeam trên spreadsheet AIUS**) → điền dòng `tutv3|CV2|<lead_CV1>|CV1|TRUE|...` → 2 người **đăng nhập lại**. Sheet vắng = không ai backup (backward-compat).

---

**2026-09-09 #2 — TÁI KIẾN TRÚC SPA-lite (gộp 12 trang → 1 shell) + GỠ DUYỆT US. Nhánh `feat/spa-shell` (chờ merge main). ⚠️ [TT] REDEPLOY GAS.**
Anh báo: chuyển tab AIUS thấy **left-menu hiện thêm/thiếu button** → rà soát: gốc là **multi-page nhân bản khung** — sidebar copy 12 file HTML đã **drift** (dashboard 12 mục · personal-score/library 10). Anh chốt hướng **Full SPA** (như SHTD). Đã làm trọn (commit từng bước trên nhánh):
- **Shell 1 nguồn** `index.html`: 1 sidebar (hash nav `#view` + RBAC `data-roles` 1 nguồn → **hết drift**) + 1 topbar chuẩn SHTD (title router-set + dark toggle + **user-pill** + **logout icon-btn**; gỡ logout ghost sidebar). MỚI `router.js` (hash router: show/hide `<section data-view>`, RBAC guard, lazy-init 1 lần, active nav) + `shell.js` (auth guard + populate user + RBAC nav + logout + home portal). MỚI `docs/DESIGN_Topbar_Button_Layout.md` (concept bố cục nút/topbar chưng từ SHTD).
- **10 view gộp vào shell** + đổi mỗi module bỏ tự-boot `DOMContentLoaded` → `Router.register(view,{title,roles,init/show})`: home·library·workflow-coverage·workflow-catalog·personal-score·leaderboard·weekly-update·review-queue·register(wizard)·dashboard. Tách 2 inline khổng lồ (leaderboard 620 + weekly-update 758 dòng) → module IIFE + `.css` riêng. `change-password`+`login` giữ standalone (layout login riêng). Chart.js CDN cho dashboard.
- **Gỡ duyệt US** (giữ milestone): FE dashboard.js (approve/reject/pending list/rejected card/approval modal) + api.js + routes.js + GAS `AdminService.gs` (`approveUseCase_/rejectUseCase_/changeUseCaseStatus_`) + `Code.gs` route. Tab "Chờ duyệt"→"Milestone chờ duyệt". **GIỮ NGUYÊN** `approveMilestone_/rejectMilestone_` + luồng KPI tuần. **⚠️ [TT] redeploy GAS.**
- **Cache-bust** `?v=` (40 asset) + **12 trang cũ → redirect stub** `index.html#view` (giữ `?tab=`/`?edit=`→hash param) → bookmark cũ vẫn chạy; demo link không đổi.
- **Verify:** Playwright **118/118** (sau vá nav-id `#navX`→`[data-view]`, URL assertion, expose global weekly cho test); mỗi view chụp ảnh 0 lỗi console; RBAC 1-nguồn (admin 12 nav · user 8). **Full suite xác nhận 118/118 xanh (4.6').**
- **Blocker:** chờ (a) test full xanh → merge main + push; (b) **[TT] redeploy GAS** (gỡ route duyệt US). Bug drift **đã trị tận gốc** (1 sidebar).

---

**2026-09-09 — CHUẨN HÓA THIẾT KẾ Pha 2: nút primary tím→CAM + DARK MODE toggle (12 trang). Thuần CSS+1 JS mới, KHÔNG đổi kiến trúc/logic/GAS. Playwright 118/118.**
Tiếp nối pha 1, đóng 2 nợ pha 2 (TD-DS-01/02) theo REF-UIUX-DESIGN-SYSTEM (Nguyên tắc 2 "nút chính = accent cam" + Nguyên tắc 8 "dark mode mặc định"):
- **TD-DS-01 — Nút primary tím→cam:** `components.css .btn-primary` dùng `--color-accent` (cam) + hover `--color-accent-dark` + glow cam. Tím (`--color-primary`) nay chỉ cho cấu trúc (sidebar/link/focus/tab underline). Đúng "1 sắc nhấn cho hành động".
- **TD-DS-02 — Dark mode toggle:** MỚI `assets/js/theme.js` (tự chứa, 0 lib ngoài): apply theme sớm trong `<head>` chống FOUC · nhớ localStorage key `aius_theme` · chèn nút toggle vào `.topbar-actions` (SVG trăng/mặt trời), fallback **nút nổi** cho trang không có topbar (login, đổi mật khẩu) · phím tắt **Ctrl+D**. Thêm `<script src="assets/js/theme.js">` vào `<head>` **12 trang app**.
- **Vá token dark** (`variables.css`): `color-scheme` light/dark (native select/scrollbar) · `--overlay-loading` đảo màu · `*-light` (success/warning/error/info/accent) → tint trong suốt ở dark (đẹp cho ô icon KPI/stat) · `--color-border-focus` sửa lệch `#7B2CBF`→`var(--color-primary)`. **Dark-polish** (components/dashboard.css, chỉ áp `[data-theme=dark]`): sáng chữ badge/alert/rq-badge/kpi-badge (chữ đậm literal trên nền tint → sáng lên cho đủ tương phản). Vá 3 chỗ nền trắng literal (`score-component`, `rq-filter-bar`, input lỗi `#FFFAFA`) → token.
- **Verify:** Playwright **118/118 PASS** (không đổi test — thuần trình bày) + chụp ảnh dark/light (dashboard, leaderboard, register, login floating, panel component mẫu): nút cam đúng, badge/alert đọc tốt cả 2 theme, sidebar/topbar/KPI dark chuẩn, toggle đúng icon. CSS ngoặc cân bằng 5/5 file, `theme.js` node --check OK.
- **Blocker:** Không. Thuần FE/CSS+JS trình bày — **KHÔNG cần redeploy GAS**. [TT] hard-refresh để thấy; bấm nút góc phải topbar (hoặc Ctrl+D) đổi sáng/tối, lựa chọn được nhớ.
- **Residual (LOW, mở TD-DS-03):** biểu đồ Chart.js chưa re-theme màu chữ/lưới theo dark (nhãn tối trên nền tối — canvas do JS vẽ, tách sau); một số status-chip sâu ở trang phụ có thể còn tông chưa tối ưu (chưa gặp lỗi đọc).

---

**2026-09-08 — CHUẨN HÓA THIẾT KẾ theo hệ SHTD (skill `design-system` của hub AIOS) — Pha 1. Thuần CSS, KHÔNG đổi kiến trúc/class/logic. [TT] ĐÃ DUYỆT bản sắc.**
Anh Tuân giao chuẩn hóa UIUX các dự án theo SHTD (sản phẩm hài lòng nhất); AIUS là dự án đầu. AIUS vốn có "TPBank BIZ DS v3.0" riêng (token-hóa, multi-page 12 trang) nhưng **lệch** SHTD (tím `#7B2CBF`+gold, font Inter, không dark). Áp **Trung dung** (rủi ro thấp — vì token-hóa nên chỉ sửa 3 file CSS nền, giữ nguyên kiến trúc+class+118 test):
- `assets/css/variables.css`: palette → tím SHTD `#4B1FAF` + accent **cam `#FF7A00`** (thay tím nhạt + gold); sidebar gradient SHTD `linear-gradient(175deg,#3B0D9B,#220A6B)`; `--font-family` → **DM Sans** (+`--font-mono` DM Mono); `--radius-xl` 20→18 (card khớp SHTD radius-lg); shadow → bóng mềm SHTD; **+khối `[data-theme="dark"]`** token dark sẵn (chưa bật — chờ pha 2 toggle).
- `assets/css/base.css`: `@import` Google Font Inter → **DM Sans + DM Mono** (đổi 1 dòng, KHÔNG đụng 12 file HTML).
- `assets/css/layout.css`: thanh active menu (`.sidebar-nav-item.is-active::before`) trắng → **cam** (dấu ấn SHTD).
- **Verify: Playwright 118/118 PASS** (4.9') + ảnh chụp xác nhận đúng "gu" (sidebar tím + active bar cam + DM Sans). Thuần trình bày → 0 chạm DOM/logic/GAS.
- **CỐ Ý chưa làm (pha 2, chờ [TT] khi cần):** nút primary vẫn **tím** (SHTD dùng cam cho hành động chính — chưa đổi để tránh thay đổi thị giác lớn) · **dark-mode toggle** 12 trang (token đã sẵn, thiếu nút+persist).

---

**2026-08-31 #6 — [TT] REDEPLOY GAS + SMOKE OK → 4 CR (#5) LIVE.** CR1 Team tự điền · CR2a đăng ký không còn Lĩnh vực · CR2b dashboard "Nhóm workflow" · CR2c trang Độ phủ Workflow — đều hiệu lực production. Blocker coupling CR2a đã đóng.

---

**2026-08-31 #5 — 2 CR: Team default + bỏ Lĩnh vực · Dashboard theo Workflow · trang Độ phủ Workflow.** CR1 form đăng ký tự chọn Team=team user (sửa được). CR2a bỏ "Lĩnh vực" (Business_Category) khỏi đăng ký + gỡ `REQUIRED_FIELDS_CREATE`. CR2b dashboard tổng hợp theo **Nhóm workflow** (thay Lĩnh vực). CR2c trang MỚI **Độ phủ Workflow** (ma trận catalog vs US đăng ký + drill). BE: `listUseCases_` +workflow/workflow_group. Verify **Playwright 118/118**. **⚠️ [TT] redeploy GAS TRƯỚC rồi hard-refresh FE** (CR2a: FE mới trên GAS cũ → đăng ký fail; GAS mới backward-compat). Xem SESSION_HANDOVER #5.

---

**2026-08-31 #4 — BỎ bước duyệt: US nộp xong vào REVIEW luôn.** DEBUG "AIUS-0343 không hiện ở Review" → gốc `review-queue.js._load` chỉ nạp `status==='Approved'`. [TT] chốt bỏ bước duyệt → `_load` nạp `listUseCases({limit:0})` + loại `draft/rejected` → US Submitted vào review ngay. Backend council scoring không gate status → **FE-only, không redeploy**. Verify **Playwright 112/112**. Kèm helper GAS `resetUseCaseIdCounter()` ([TT] xóa DB cũ → clear bộ đếm về AIUS-0001; hoặc sửa tay CONFIG!NEXT_ID=1).

---

**2026-08-31 #3 — VERIFY LIVE PRODUCTION Round 2 T2: PASS.** Sau [TT] redeploy GAS (link không đổi): dedup create cùng reqId ×3 → **1 record** (0 trùng); control reqId khác → record mới; dedup update → Edit_Version chỉ +1. Latency thật: create cold 7,989ms → dedup-hit ~1,800ms; list 3,385→1,259ms (cache R1). REQ_DEDUP tự sinh OK. **[TT] xóa tay 2 dòng probe** `__CC_IDEM_PROBE_DELETE_ME__` (đã reject).

---

**2026-08-31 #2 — ROUND 2 T2: CHỐNG TIMEOUT/MẤT/TRÙNG KHI GHI (TRIỆT ĐỂ).** Idempotency `Req_ID`: server dedup 2 tầng (sheet `REQ_DEDUP` bền + CacheService) trong `IdempotencyService.gs`; `createUseCase_` lock+dedup, `updateUseCase_` dedup lock-free. Client: reqId ổn định theo phiên form + khóa nút Gửi + retry an toàn (GET-JSONP, chỉ khi có reqId). Verify **Playwright 111/111** (+4 test `10-idempotency`). **⚠️ [TT] redeploy GAS** (dán TẤT CẢ .gs — MỚI `IdempotencyService.gs`, `Config.gs` +`REQ_DEDUP`); sheet tự tạo khi ghi lần đầu / `setupReqDedupSheet()`; verify `testIdempotencyStore()`. Xem TECH_DEBT delta 2026-08-31 #2.

---

**2026-08-31 — CLEAR TECH DEBT (sau [TT] redeploy GAS + smoke OK).** ✅ UC-DETAIL-DUP-01 ĐÓNG (dashboard.js dùng chung `uc-detail-view.js`) · ✅ gỡ dead code (`isValidUrl_`, CSS `.sptd-*` −193 dòng, doc H1→archive) · ✅ đóng deploy-gated (H1-CLEANUP-01 + SCORING-H2-MONTHLY migration). Verify **Playwright 107/107**. Còn treo (Nhóm C — cần [TT]/phiên riêng): nguồn nhập `Evidence_Link`, Round 2 T2 (feature), WRITE-TRANSPORT-01 residual. Xem TECH_DEBT delta 2026-08-31.

---

**CR 2 mục — CODE XONG + TEST 104/104 PASS 2026-08-28. ⚠️ Mục tiêu 1 CẦN [TT] REDEPLOY GAS; Mục tiêu 2 chỉ hard-refresh.**
Hai CR do [TT] giao (sau khi đã redeploy GAS tuning R1 + smoke test OK):
- **Mục tiêu 1 — Cập nhật tuần cho phép sửa Prompt & Luồng xử lý AI.** Form `weekly-update.html` thêm **mục accordion "Cập nhật Prompt & Luồng xử lý AI (nếu có thay đổi)"** (mặc định đóng): 1 ô Luồng AI (`Flow_Description`) + 8 ô Prompt (`Prompt_*`). Chọn UC → **fetch full detail** (`Api.getUseCase`) prefill giá trị hiện tại. Gửi kèm submit tuần **chỉ khi** đã nạp full (`_fullDetailLoaded`) VÀ user đã mở mục (`_promptTouched`) → **không ghi đè rỗng** khi fetch lỗi/không đụng. Backend `submitWeeklyUpdate_` (AdminService.gs): ghi `Flow_Description`+`Prompt_*` thẳng MASTER (nội dung, KHÔNG gate milestone/KPI) + **snapshot vào WEEKLY_LOG** (10 cột mới, `ensureSheetColumns_` tự thêm — không cần setup tay). Timeline hiện badge **"✦ Cập nhật Prompt/Luồng AI"** ở kỳ có sửa. [TT] chốt: ghi đè + lưu snapshot lịch sử.
- **Mục tiêu 2 — Hàng đợi Review: vừa xem chi tiết US vừa duyệt (panel 2 cột).** CR cũ "bấm US xem chi tiết" thực chất **chưa làm** (panel chỉ chấm điểm). Nay `review-panel` mở rộng `min(1080px)` + thân **2 cột**: TRÁI = chi tiết US đầy đủ (nghiệp vụ · luồng AI & prompt · demo · HDSD, cuộn dọc) + nút **Copy prompt**; PHẢI = khối chấm điểm hội đồng (dính). Màn ≤860px xếp dọc. Chi tiết nạp qua **module mới `assets/js/uc-detail-view.js`** (tách render từ dashboard.js → dùng chung, tránh trùng); fetch full detail (`Api.getUseCase`), render nhanh từ list rồi làm giàu. **FE-only** — không đụng GAS.
- **Files:** *(FE)* `assets/js/uc-detail-view.js` (MỚI), `review-queue.html`, `assets/js/review-queue.js`, `assets/css/dashboard.css` (+CSS `.review-panel--split`/`.rp-split`), `weekly-update.html`. *(GAS — Mục tiêu 1)* `AdminService.gs` (`submitWeeklyUpdate_` + `getWeeklyLog_`), `Config.gs` (`WEEKLY_LOG_HEADERS` +10 cột). *(test)* `tests/03-review-queue.spec.js` +1, `tests/weekly-update.spec.js` +1 (T12).
- **Verify:** Playwright **104/104 PASS** (03 +panel-2-cột/detail/copy-prompt · weekly T12 accordion+prefill · +01/04/05/06/07/08/09/T10/T11 regression). Syntax `node --check`/`new Function` OK.
- **⚠️ [TT] cần:** **Redeploy GAS** (áp Mục tiêu 1 — `AdminService.gs`+`Config.gs`; dán TẤT CẢ .gs, bài học `SHEET-SPAM-01`). Mục tiêu 2 chỉ hard-refresh. Sau redeploy: nghiệm thu sửa prompt ở cập nhật tuần (mở accordion → sửa → gửi → timeline badge ✦ · MASTER cập nhật) + review panel 2 cột.

---

**TUNING BE — Round 1 (cache reads theo version + tối ưu lookup ghi) — CODE XONG 2026-08-26. ⚠️ CẦN [TT] REDEPLOY GAS.**
[TT] báo hệ thống AIUS chậm (load rất chậm, hay mất kết nối, ghi chậm). Scan BE → tune (SHTD chỉ là tham chiếu). Backend-only (0 file FE).
- **Chẩn đoán:** `list` đọc full MASTER (N×99) + User_Master **mỗi lần**; `dashboard` cache theo **thời gian 30' (stale sau ghi) + lossy** (mất top_performers…); `updateUseCase_` + verify-sau-ghi (`getUseCaseById_`) đọc **full sheet** chỉ để tìm 1 dòng. Không version-gate.
- **T1 — Cache reads theo VERSION:** mới `CacheLayer.gs` (`AIUS_DATA_VER` + CacheService gzip). Bump version **tập trung** ở `doGet`/`doPost` khi action là write (danh sách `_AIUS_WRITE_ACTIONS`). `getDashboardSummary_` + `listUseCases_` cache theo `version(+filter)` → không đổi = trả cache (bỏ đọc sheet); ĐỔI = tính live. **Dashboard nay tươi + FULL + nhanh** (bỏ đường cache lossy 30').
- **T3 — Tối ưu lookup ghi:** `findRowByKeyColumn_` (Utils) đọc **chỉ cột khóa (N×1) + 1 dòng (1×99)** thay full N×99; áp cho `updateUseCase_` + `getUseCaseById_` (verify-sau-ghi) → giảm mạnh thời gian update.
- **⚠️ [TT] cần redeploy GAS** (dán TẤT CẢ .gs cùng lúc — có file MỚI `CacheLayer.gs`; bài học `SHEET-SPAM-01`). Backend-only, FE không đổi.
- **Verify:** syntax `node --check` OK 6/6 file; không test nào (node) đụng hàm sửa; 0 file FE nên Playwright không ảnh hưởng. Nghiệm thu thật sau redeploy (đo thời gian load `list`/`dashboard` lần 2; update UC nhanh hơn).
- **Còn lại (Round 2, chưa làm):** **T2 — idempotency (`reqId` dedup) + bật retry an toàn cho write** (trị "timeout/mất/trùng") — để riêng vì chạm transport hybrid vừa fix CR#1.

---

**CR BỎ VALIDATE URL cho Demo_Link (free text) — CODE XONG 2026-08-26. ⚠️ CẦN [TT] REDEPLOY GAS.**
[TT] báo khi đăng ký US, nhập link demo ổ chung/nội bộ (không phải https://) bị server chặn: *"Lỗi gửi: Demo_Link phải là URL hợp lệ (bắt đầu bằng https://)"*.
- **Gốc:** validate **server-side** ở `assets/gas-backend/ValidationService.gs` (`validateCreate_` + `validateUpdate_`) gọi `isValidUrl_` — FE không hề validate (đã là free text).
- **Sửa:** gỡ 2 khối validate Demo_Link (create + update) → link demo là **free text** (chấp nhận `\\server\...`, localhost, SharePoint, ghi chú). Hiển thị vẫn do FE `_demoLinkHtml` lo (http → bấm được; non-web → hiện + nút Copy). `isValidUrl_` (Utils.gs) nay dead code (không caller) — dọn sau.
- **⚠️ [TT] cần redeploy GAS** (dán lại **ValidationService.gs**; nên dán TẤT CẢ .gs cùng lúc theo bài học `SHEET-SPAM-01`). Thuần backend — FE không đổi. Syntax check OK; không test unit nào cho validate (không vỡ).

---

**CR ĐĂNG KÝ US + REVIEW-QUEUE — CODE XONG + PUSH 2026-08-26 (main `73bfde1`).**
Sửa 3 CR do [TT] báo (sau khi [TT] đã deploy GAS):
- **CR#1 — Đăng ký US "timeout giả" + KHÔNG ghi được.** Gốc: đường ghi **hidden-iframe POST (v3.15.0)** KHÔNG đọc được response → mọi lỗi create/update phía server (validate/lock/…) bị che thành **"Timeout"** và US không được ghi. Kiểm chứng LIVE: **không US nào ghi được từ ~16/08**; backend create thực tế **OK** (probe ghi thành công `AIUS-0337` qua GET). **Sửa: transport HYBRID (v3.16.0)** — ưu tiên **GET-JSONP** (đọc được success/lỗi THẬT của GAS) cho payload nhỏ (đa số US); chỉ fallback iframe-POST khi payload >7500 (link demo dài, giữ fix URL-limit). + **guard `Owner_Email`** ở app.js (server REQUIRED_FIELDS_CREATE bắt buộc nhưng FE Validator không kiểm) → chặn sớm với thông báo rõ.
- **CR#2 — Tên US thành hyperlink** mở popup chi tiết ở bảng "Use case của tôi" + Explore (`.uc-name-link`).
- **CR#3 — Filter theo Người đăng ký (Owner)** ở hàng đợi review (droplist `rqOwnerFilter`).
- **FE-only — KHÔNG cần redeploy GAS** (backend đã chạy tốt); [TT] chỉ hard-refresh.
- **[TT] cần:** hard-refresh + nghiệm thu đăng ký (US hiện ở "Của tôi") + **xoá tay dòng probe `AIUS-0337`** (`__CC_PROBE_DELETE_ME__`) trong Google Sheet.
- **Verify:** Playwright **102/102** (viết lại `05-create-write-ops` cho hybrid GET-nhỏ/POST-lớn + test lõi: lỗi server hiện **message THẬT**, không "timeout" giả). **Residual:** payload >7500 vẫn đi POST — nếu POST hỏng thật trên live thì ca link-demo-dài hiếm *có thể* còn lỗi (nay hiện cảnh báo rõ); cần reproduce browser để đóng hẳn → TECH_DEBT `WRITE-TRANSPORT-01`.

---

**DỌN DẸP H1 (cũ) — tách khỏi H2, giữ ghi chú — CODE XONG 2026-08-26 (main).**
Mục tiêu: gỡ dấu vết mô hình H1 khỏi code đang chạy, lưu ghi chú ở `archive/h1/` (không deploy), không lẫn với H2.
- **Archive** (`archive/h1/` + README): `ScoringEngine.gs` (auto-score 70/30), `scoring.js`, `sptd-scoring.js`, `manager-review.html`, HDSD H1 (`HDSD_Champion_*`, `HDSD_CapNhatTuan_*`, `HUONG_DAN_NHAP_LIEU.txt`), builder/capture H1 + `screenshots/` (9 ảnh), test H1 (`test-sptd-scoring.js`, `test-governance-ui.js`, `scoring-test.html`).
- **Gỡ code đang chạy:** routes GAS `manager-review`/`champion-review`/`score-recalc`/`rank-recalc` + hàm `submitManagerReview_`/`submitChampionReview_` (AdminService) + toàn bộ `ScoringEngine.gs`; **ngừng gọi `scoreUseCase_`** khi tạo/sửa UC + cập nhật tuần + duyệt milestone. Dashboard: gỡ tab "Điểm SPTD" (ẩn) + `renderSPTDTab`/`_renderSPTD*`/`_exportSPTDCSV` + include `sptd-scoring.js`. FE api/routes bỏ entry H1.
- **⚠️ Thay đổi hành vi (chủ đích, theo lựa chọn "gỡ hẳn"):** milestone khi cập nhật tuần nay CHỈ theo **đổi stage** (bỏ "điểm auto tăng"); UC mới có `Total_Score` rỗng đến khi hội đồng H2 chấm (đúng H2). Role `champion` vẫn nhận như `teamlead` (giữ shim `auth.js`).
- **⚠️ [TT] cần redeploy GAS** (đã gỡ ScoringEngine.gs + routes + call site). Verify: unit scoring-h2 **71/71** + Playwright full (chạy lại sau dọn). Chi tiết: TECH_DEBT `H1-CLEANUP-01` + `archive/h1/README.md`.

---

**CR chấm điểm cá nhân theo THÁNG + rà soát UI chấm điểm — CODE XONG 2026-08-26 (main).**
Theo yêu cầu [TT] (4 CR):
- **CR#1 — Điểm năng lực (M-KPI-2) chấm THEO THÁNG.** `PERSONAL_SCORE` +cột `Month`; upsert theo **(Username, Month)** (nhiều dòng/member). M-KPI-2 cuối kỳ = **TRUNG BÌNH các tháng ĐÃ chấm** (tháng trống bỏ qua). Khóa học/lan tỏa/điểm trừ **không theo tháng** (đọc dòng tháng mới nhất). Kỳ H2 = **08–12/2026** (droplist). `_memberKpiFor_`/`listPersonalScores_`/`_buildKpiContext_` gộp theo member.
- **CR#2 — Panel chấm cá nhân hiện RÕ từng nhóm điểm.** Route mới **`member-kpi-preview`** trả M1(US)/M2/M3/M4/trừ/final. Panel bố cục 4 nhóm: **M-KPI-1 US** (hội đồng — chỉ đọc) · **M-KPI-2** (teamlead chấm theo tháng) · **KPI khác** · **KPI tổng hợp dự kiến**.
- **CR#3 — Chuẩn hóa slider (cả chấm cá nhân + hội đồng).** Component chung `assets/js/score-slider.js`: **mặc định 0** khi chấm mới, **giữ điểm đã lưu** khi sửa; **giá trị hiện NGAY TRÊN thanh** (bubble theo núm) — bỏ label giá trị chiếm dòng.
- **CR#4 — Dòng EVD (link bằng chứng ổ share, chỉ hiển thị).** Panel cá nhân: cột mới `Evidence_Link` (đọc-only, nguồn nhập sau). Review-queue: dòng EVD = `Demo_Link` của UC (bấm được).
- **Việc thủ công [TT] trước live:** deploy GAS (New version) + chạy lại **`setupScoringH2Sheets()`** (thêm cột `Month` + `Evidence_Link` vào `PERSONAL_SCORE`). Sau đó hard-refresh.
- **Verify:** unit `test-scoring-h2.js` **71/71** (+TB tháng/h2Months); Playwright `03` +2 (slider-0/bubble + EVD), `09-personal-score` **4/4** (droplist tháng · US · slider · submit-Month). *(chi tiết H2_PLAN §9)*

---

**H2 Giai đoạn 3 — Mô hình chấm điểm mới — CODE XONG 2026-08-25 (branch `feat/h2-scoring`).**
Thay auto-score 70/30 + SPTD 80-10-10 bằng bộ KPI H2 đầy đủ.
- **Đợt 1 (lõi member scoring) — ĐÃ DEPLOY GAS + MERGE main + PUSH:** **Điểm US** (hội đồng 4 teamlead, 3 tiêu chí 0–10, 30/40/30, điểm cuối = bình quân) + **Điểm cá nhân** (teamlead, 4 tiêu chí 0–10, 30/20/30/20). GAS `ScoringServiceH2.gs` (sheets `UC_COUNCIL_SCORE`+`PERSONAL_SCORE`); FE review-queue viết lại + `personal-score.html` mới + leaderboard 2 tab + ẩn tab SPTD.
- **Đợt 2 (KPI tổng hợp) — CHỜ DEPLOY GAS + MERGE main:** **Member KPI** = M1(US·40) + M2(năng lực·30) + M3(khóa học·15) + M4(lan tỏa·15) − trừ milestone (−2%/mốc, cap 10). **Teamlead** = T1(60) + T2(% team ≥70%·40). **PM bản A** = A1/A2 tự động + A3/A4 nhập tay. `PERSONAL_SCORE` +4 cột (teamlead nhập khóa học/lan tỏa/milestone cùng lúc); route `kpi-leaderboard`; leaderboard +2 tab (KPI tổng hợp/KPI Teamlead) + PM card. `scoring-h2.js` unit test **62/62**.
- **KPI PM chốt bản A (30/20/30/20) tại hub AIOS** (D10/D11). **Việc thủ công trước live (Đợt 2):** deploy GAS (New version) + chạy lại `setupScoringH2Sheets()` (thêm 4 cột `PERSONAL_SCORE`) → smoke test → merge main. Chi tiết: `AI_CONTEXT/H2_PLAN.md §8`. Quản trị chương trình: AIOS hub `binh-dan-hoa-ai-H2/`.

**Last updated:** 2026-08-18
**H2 Giai đoạn 1 — ĐÃ MERGE `main` + PUSH (2026-08-18):** **Auth dùng chung user/mật khẩu với SHTD-Dashboard** đã merge vào `main` (fast-forward `fc894b5..2e14332`) và push `origin/main`. Login đổi từ username-only → **username+password** (SHA-256 + token HMAC), nguồn user = sheet `User_Master` trên spreadsheet SHTD `1cpg1p…`; role `champion`→`teamlead`; quản lý user + đổi/đặt-lại mật khẩu qua User_Master; `change-password.html` mới. GAS đã deploy (AUTH_SECRET, URL không đổi). Test local: Playwright 98/98 · SPTD 34/34 · KPI 38/38 · ID 14/14. Kế hoạch đầy đủ: `AI_CONTEXT/H2_PLAN.md`.
> ✅ **Login thật đã chạy trên LIVE (2026-08-18).** Lỗi login lúc đầu do **quên set `AUTH_SECRET` trong Script Properties của project GAS AI US** (per-project — set bên SHTD không tự sang AI US); đã bổ sung → OK. Còn nợ (không chặn): smoke test change-password + admin user-mgmt + verify token ở approve/reject để chắc `AUTH_SECRET` hai bên khớp tuyệt đối.

**Dọn rác nguồn user (2026-08-18, Part 3) — nguồn user DUY NHẤT = `User_Master` (SHTD).** Gỡ hẳn quản lý user khỏi AI US (users.html/js + tab dashboard + routes user-upsert/reset/sync + hàm ghi User_Master) + sheet USERS nội bộ + `UserService.gs`/`MigrationService.gs`/`FixOwnerNameMigration.gs`. AI US chỉ ĐỌC User_Master (login/role/KPI) + đổi mật khẩu tự phục vụ (`change-password.html`, nav mới "Đổi mật khẩu"). `normalizeUser_`→Utils.gs. Fallback admin tối thiểu giữ (Config/env ADMIN_EMAILS); bỏ CHAMPION_USERS. Test 88/88 · unit đủ. **⚠️ Cần redeploy GAS.** (Team Số split: script `WorkflowSeedTeamSo.gs` committed nhưng DORMANT — chờ duyệt WF/US + chạy `seedTeamSoWorkflows()`.)

**H2 Giai đoạn 2 — Nhập liệu theo Workflow: ĐÃ DEPLOY GAS + MERGE main + PUSH (2026-08-18).** GAS deployed (URL không đổi). Đã merge `feat/h2-workflow-input` → `main` + push. ⚠️ **Kiểm tra đã chạy `seedWorkflowCatalog()` chưa** — nếu chưa, `WORKFLOW_CATALOG` rỗng → droplist Workflow trống (FE fallback US nhập tự do, không vỡ). Còn nợ (không chặn): smoke test đăng ký theo Workflow trên live + trang `workflow-catalog.html`. Wizard Step 1 thêm droplist **Workflow (bắt buộc) → Use case (dependent, từ danh mục) + "Khác — nhập tự do"**; nguồn = sheet `WORKFLOW_CATALOG` (69 US) lọc theo Team qua `TEAM_GROUP_MAP`; MASTER_DATA thêm cột `Workflow`/`Workflow_Group`. Kèm **trang Admin `workflow-catalog.html`** (thêm/sửa/xóa/đổi-tên Workflow+US, admin-only). GAS mới: `WorkflowService.gs` + `WorkflowSeedData.gs`, routes `workflow-catalog`(public)/`workflow-list|upsert|delete|rename`(admin). Test local: Playwright 98/98 · SPTD 34/34 · KPI 38/38 · ID 14/14. **Việc thủ công trước khi live: deploy GAS + chạy `seedWorkflowCatalog()` + smoke test → merge main** (xem H2_PLAN §8 / TODO_NEXT).
**Version (main):** 3.15.0 — (1) Duyệt milestone dùng chung modal chi tiết US 4 section + khối "Nội dung điều chỉnh" trước khi duyệt; (2) Link demo bấm được + Copy trong mọi popup duyệt/chi tiết US; (3) Fix triệt để lỗi link demo dài (ổ chung) làm hỏng create — chuyển create/update sang **hidden-iframe POST + verify** (bỏ giới hạn URL ~8KB). ✅ **LIVE** — GAS deployed 3 file (URL không đổi) + FE pushed `main` (`fc894b5`).
**Prev:** 3.14.0 — Milestone cập nhật tuần → KPI có phê duyệt Admin (2026-07-31, LIVE `8a786a4`) · 3.13.0 — nối `Active_User_Count` (Adoption) end-to-end (2026-07-30) · 3.12.3 (Wording login, 2026-07-29) · 3.12.2 (DATA-LIMIT-01, 2026-07-27) · 3.12.0 (Điểm SPTD tab)
**Org name (chuẩn):** Trung tâm Sản phẩm & Giải pháp Tín dụng — short form hiển thị = "TT SPTD"
**Data migration:** ✅ Team BL1 + BL2 → Team BL hoàn tất (2026-07-07) — LOOKUP + MASTER_DATA + USERS + DASHBOARD cache cleared
**Project location:** `D:\Workspace\Production\ai-usecase-platform` (moved from `D:\Công việc\Vibecode\` on 2026-06-19)

---

## Architecture Overview

### Pages & Routes
| URL | File | Auth | Description |
|-----|------|------|-------------|
| `/login.html` | `login.html` | Public | Login page — username only |
| `/index.html` | `index.html` | User+ | Portal home (service cards) |
| `/register.html` | `register.html` | User+ | Wizard 4-step + scoring preview + self-assessment sliders |
| `/dashboard.html` | `dashboard.html` | User+ | Dashboard (admin: all tabs; user: My/Explore/KPI) |
| `/users.html` | `users.html` | Admin only | Standalone user management page |
| `/review-queue.html` | `review-queue.html` | Champion+ | Champion review queue — 3 sections + slide-in panel |
| `/manager-review.html` | `manager-review.html` | Champion+ | Legacy review page — sidebar Pattern A synced (NAV-01 2026-06-22) |

### Auth Flow
```
Any page → AuthService.requireAuth()
  → not logged in → login.html?return=<page>
  → login form submit → AuthService.login(username)
    → GAS ?action=user-login → role from USERS sheet
    → fallback: role = 'admin' if username in APP_CONFIG.ADMIN_EMAILS
    →           role = 'champion' if username in APP_CONFIG.CHAMPION_USERS
    →           else role = 'user'
    → store to sessionStorage['ai_user_session']
  → redirect to return URL or index.html

users.html → AuthService.requireAdmin()
  → not logged in → login.html
  → logged in but not admin → index.html

review-queue.html → AuthService.requireChampionOrAdmin()
  → not logged in → login.html
  → logged in but role is 'user' → index.html
  → admin or champion → show review queue
```

### Session Storage Keys
| Key | Type | Owner | Notes |
|-----|------|-------|-------|
| `ai_user_session` | JSON object | `auth.js` | `{email, displayName, role, loginAt}` |
| `ai_admin_email` | string | legacy + `auth.js` | Written for dashboard.js backward compat |

### Script Load Order (register.html)
```
env.js → auth.js → [auth guard inline] → routes.js → constants.js
→ helpers.js → storage.js → api.js → validation.js → toast.js
→ duplicate-check.js → form-mapper.js → wizard.js → scoring.js → app.js
```

### Script Load Order (users.html)
```
env.js → auth.js → [requireAdmin inline] → routes.js → toast.js → api.js → users.js
```

### Script Load Order (review-queue.html)
```
env.js → auth.js → [requireChampionOrAdmin inline] → routes.js → toast.js → api.js → scoring.js → review-queue.js
```

### Script Load Order (dashboard.html)
```
env.js → auth.js → routes.js → api.js → sptd-scoring.js → dashboard.js
```

### Script Load Order (index.html / portal)
```
env.js → auth.js → [inline portal script]
```

---

## Frontend — ✅ Hoàn chỉnh

| Area | Status | Notes |
|---|---|---|
| Login page | ✅ | Username-based (no email validation), `type="text"`; URL redirect fix v3.6.1 |
| Portal home | ✅ | Sidebar layout, SVG icons, same shell as dashboard |
| Register/Wizard | ✅ | Sidebar layout; auto-fill Owner_Name (editable); Owner_Email ẩn — inject silent; UseCase_ID fetched fresh tại submit time (v3.6.3); special chars fully handled (v3.7.0); timeout 45s + smart recovery (v3.7.1); HTTP 400 Prompt_Context fix (v3.7.2) |
| AuthService | ✅ | Username login; no regex; `ADMIN_EMAILS` = username list |
| Auth guard | ✅ | All pages redirect to login if not authenticated |
| Auth logout | ✅ | Sidebar logout button trên tất cả pages |
| Backward compat `?edit=` | ✅ | `index.html` redirects `?edit=` → `register.html` |
| Wizard 4-step | ✅ | `register.html` |
| Auto-fill owner fields | ✅ | Owner_Name auto-fill (editable); Owner_Email hidden + silent inject khi submit |
| Unique UseCase ID | ✅ | v3.6.3 — ID fetched fresh tại submit; GAS `_assignUseCaseId_()` validate trong lock; fallback generate nếu collision |
| Dashboard (admin) | ✅ | Auto-load tất cả tabs khi login; approve/reject confirmed working |
| Dashboard (user) | ✅ | My Cases + Khám phá tabs |
| My US feature | ✅ | Tab trong dashboard; **v3.12.2 (2026-07-27)**: fetch theo owner ở server (`owner_login`+`owner_name`, GAS lọc TRƯỚC slice) → luôn đủ UC kể cả cũ; hết lệ thuộc global cap 200 |
| Data completeness (DATA-LIMIT-01) | ✅ | **NEW v3.12.2 (2026-07-27)** — org-wide loads (`_allList`, pending, review-queue, manager-review) dùng `limit:0`=tất cả; GAS `listUseCases_` `limit<=0`→không cắt + owner filter trả full. KPI/SPTD/Khám phá/Tất cả nay đầy đủ data cũ. Commit `3c7463e`, GAS deployed |
| Explore (Khám phá) | ✅ | NEW v3.3 — All approved UCs from org; searchable; all users |
| US Detail popup | ✅ | 4-section view; progressive load; approve/reject inline; Copy Prompt button |
| Drill-down list popup | ✅ | NEW v3.5 — Click KPI cards / chart segments/bars → popup bảng lọc → Chi tiết |
| recentTable Chi tiết | ✅ | NEW v3.5 — Nút Chi tiết đồng bộ với các bảng khác |
| Filter tab Tất cả | ✅ | NEW v3.6 — Multi-select status pills + team dropdown + search kết hợp + count badge |
| Box Từ chối | ✅ | NEW v3.6 — Rejected card trong tab Tổng quan; preview 5 + Xem tất cả; Chi tiết đầy đủ |
| Copy Prompt | ✅ | NEW v3.3 — 8 prompt fields → clipboard; hiện sau khi full data load |
| Approval flow | ✅ | Confirmed working; confirm button re-enable fix v3.6.2 |
| Auto-load on startup | ✅ | NEW v3.3 — _loadStartupData() thay lazy tab-click loading |
| Sidebar UI sync | ✅ | v3.10.3 (2026-06-18) — Đồng bộ Pattern A sidebar trên toàn bộ pages: leaderboard/weekly-update thêm navUsers+navReviewQueue, xóa navManagerReview, thay inline JS bằng AuthService; users/review-queue Pattern B → A brand, role="menubar", section label Quản lý, topbar CSS class chuẩn |
| Scoring display (KPI + detail) | ✅ | NEW v3.10.4 (2026-06-18) — KPI tab drill-down shows score columns (Auto/Champion/Tổng/Rank/Nhận xét); unscored UCs get "chưa thực hiện chấm điểm" badge; detail popup has "★ Đánh giá & Điểm số" section with rank badge + champion breakdown |
| Leaderboard score columns | ✅ | NEW 2026-06-19 — 3 separate columns Auto/70 · Champion/30 · Tổng/100 + Comment replacing old progress bar; rows clickable → full detail popup (4 sections + score, read-only); Category tab also clickable; `review_comment` deployed in GAS 2026-06-22 |
| Review queue filter | ✅ | NEW v3.10.4 (2026-06-18) — Filter bar on review-queue.html: search, team dropdown (admin only), section pills, result counter |
| UC Picker Modal (weekly-update) | ✅ | NEW v3.11 (2026-06-22) — `weekly-update.html` replaces `<select>` dropdown with full modal table; search + stage filter; role-based: admin=all, champion=own team, user=own email/name; `display:none/flex` pattern for Playwright; `_pickerBuilt` lazy-build flag |
| Stage lifecycle S1→S4 | ✅ | NEW v3.11 (2026-06-22) — weekly-update.html stage upgrade toggle + checklist gate + S4 special fields (scalePlan, scaleRisks); WEEKLY_LOG sheet append-only history; timeline view after submit |
| FILTER-01 fix | ✅ | 2026-06-22 — `dashboard.js _populateTeamFilter()`: added `_filterAll.team = teamSel.value` after innerHTML rebuild to sync stale state |
| PERF-02 fix | ✅ | 2026-06-22 — `dashboard.js _loadTabData('my')`: added `if (_myList.length === 0)` guard; prevents double-fetch after startup |
| NAV-01 fix | ✅ | 2026-06-22 — `manager-review.html`: full Pattern A sidebar (Trang chủ first, Hệ thống removed, navUsers/navReviewQueue added, sidebarUserRole fixed) |
| Home page service cards | ✅ | NEW v3.10.4 (2026-06-18) — PORTAL_SERVICES expanded 2→8 items (2 sections); role-aware; champion included |
| Sidebar "Trang chủ" first | ✅ | NEW v3.10.4 (2026-06-18) — Trang chủ nav item moved to first position; "Hệ thống" section removed from 7 pages |
| TPBank sidebar UI | ✅ | Tất cả pages dùng sidebar — consistent layout, Pattern A (sidebar-brand + Bình dân hóa AI) |
| Heroicons SVG | ✅ | Tất cả emoji → SVG inline (dashboard, register, index) |
| Chart.js charts | ✅ | doughnut + stacked horizontal bar (Team & Category); CSS fallback nếu CDN fail |
| Stacked breakdown charts | ✅ | NEW v3.8.0 — Team & Category bars phân tách màu theo trạng thái UC; click segment → popup lọc đúng group + status |
| KPI & Tiến độ tab | ✅ | v3.10.2 — Week nav ‹/› xem lại tuần trước; chỉ đếm Approved UCs; `KPI_EXCLUDED_USERS` loại directors (cuongvm1); render ngay không chờ getUsers(); 15/15 Playwright PASS. BUG FIX 2026-06-29: inactive user (active=false) bị loại kể cả khi có UC cũ trong _allList |
| User management | ✅ | NEW v3.10.0 — Sheet USERS trong GAS; case-insensitive (normalizeUser_); login async validates GAS; admin tab quản lý users; sync từ MASTER_DATA |
| Standalone users.html | ✅ | NEW v3.10.2 (2026-06-17) — Separate page (not dashboard tab); admin-only; table + add/edit modal; champion role option |
| Champion role | ✅ | NEW v3.10.2 (2026-06-17) — New role between admin and user; team-scoped UC review; scores Quality/BV/Innovation 0–10; USERS sheet is source of truth |
| Review queue page | ✅ | NEW v3.10.2 (2026-06-17) — review-queue.html; 3 queues: Chờ đánh giá/Đang review/Đã hoàn thành; slide-in review panel with sliders + projected score |
| Scoring preview (register) | ✅ | NEW v3.10.2 (2026-06-17) — Live scoring ring + bars while filling wizard; self-assessment BV + Innovation sliders; Quality shown as 0 (TBD) |
| Score display (explore) | ✅ | NEW v3.10.2 (2026-06-17) — Score chip on approved UCs in Explore tab; rank color badge |
| ScoringEngine JS module | ✅ | NEW v3.10.2 (2026-06-17) — assets/js/scoring.js; mirrors GAS ScoringEngine.gs; used by register.html preview + review-queue.html panel |
| Adoption scoring input | ✅ | NEW v3.13.0 (2026-07-30) — trường `Active_User_Count` ("Số người dùng thực tế") nối end-to-end: register wizard + cập nhật tuần → nguồn điểm Adoption (max 20đ). Trước đây không có ô nhập → Adoption luôn=0. GAS deployed. UC cũ cần `recalculateAllScores_()` (SCORE-BACKFILL-01) |
| Milestone cập nhật tuần → KPI | ✅ | NEW v3.14.0 (2026-07-31) — weekly-update chuyển Stage/nâng điểm = "milestone" → giữ pending, Admin duyệt ở tab "Chờ duyệt" (section riêng) mới áp Stage/điểm + tính KPI (+1 Owner ở tuần Log_Date, cộng dồn). SPTD cộng số lượng + tuần đạt. `_buildKPIData` + `sptd-scoring.js` cộng milestone đã duyệt. 13 unit test + 5 E2E mới |
| Duyệt milestone = xem chi tiết US | ✅ | NEW v3.15.0 (2026-08-02) — card milestone → 1 nút "Xem chi tiết & Duyệt" mở `openDetail(uc, milestone)` = modal 4 section US + khối "Nội dung điều chỉnh chờ duyệt" (Stage/Điểm cũ→mới, ghi chú tuần). Duyệt/Từ chối inline (bỏ `window.prompt`). Đóng MILESTONE-PROMPT-01 |
| Link demo bấm được + Copy | ✅ | NEW v3.15.0 (2026-08-02) — modal chi tiết US, popup duyệt milestone, leaderboard detail, cột Demo list drill-down. `http(s)` → `<a target=_blank>`; ổ chung/UNC/`file://` → text + Copy (base64 onclick). `_demoLinkHtml`/`_demoField` (dashboard) + `_lbDemoField` (leaderboard) |
| Write transport (create/update) | ✅ | CHANGED v3.15.0 (2026-08-02) — create/update chuyển từ JSONP GET (giới hạn URL ~8KB) sang **hidden-iframe FORM POST + verify `getUseCase`**. Fix triệt để lỗi link demo dài (ổ chung) → HTTP 400. Bỏ ngưỡng 7500 cho write (giữ cho GET nhỏ). ⚠️ Cần GAS `doPost` mới (decode payload field) |
| Điểm SPTD tab | ✅ | NEW v3.12 (2026-07-08) — Tab "Điểm SPTD" trên dashboard; công thức 80-10-10 (quality avg/qty/weeks); T0=2026-06-01; leaderboard public + my card + formula box + UC list + timeline + CSV export (admin); SPTDScoring IIFE module; 29/29 unit tests + 10/10 Playwright |
| Playwright test suite | ✅ | 95/95 pass (2026-07-08) — 7 spec files; +10 SPTD tests (06-sptd-tab.spec.js) |
| KPI week date format | ✅ | fix `91c4a00` — manual `DD/MM` formatter thay `toLocaleDateString` (locale inconsistency trên Chromium/Windows) |
| Responsive | ✅ | Sidebar collapse 1024px áp dụng toàn bộ pages |

## Backend (GAS) — ✅ Deployed

**Active deployment URL:** `AKfycbypN8afAl2zQwpR7K6k1-699g3HAhFAIqAOtDn3qY1nJWzuN1bd8n99bzRUzaV8ZMyTCw`
**OAuth:** ✅ Authorized | **GAS code sync:** ✅ Đã deploy đủ — v3.15.0 deployed 2026-08-02, URL không đổi.

**Last redeploy (v3.15.0, 2026-08-02):** `Code.gs` (`doPost` decode `payload` base64url form field — nhận create/update từ FE iframe POST), `UseCaseService.gs` (`getUseCaseById_` fallback tra `UseCase_ID` — verify create), `AdminService.gs` (`listUseCases_` trả `demo_status`+`demo_link`). Edit deployment → New version, URL không đổi. FE pushed `main` `fc894b5`.

**Last redeploy (2026-07-31, v3.14.0):** `Config.gs` (WEEKLY_LOG +8 cột milestone + MILESTONE_STATUS), `Utils.gs` (ensureSheetColumns_ + updateRowByField_), `AdminService.gs` (submitWeeklyUpdate_ milestone gate + listMilestones_/approveMilestone_/rejectMilestone_ + migrateWeeklyLogSchema()), `Code.gs` (routes milestone-list/approve/reject). URL không đổi. `migrateWeeklyLogSchema()` đã chạy. — commit `8a786a4`

**Prev redeploy (2026-07-27):** `AdminService.gs` (listUseCases_ owner filter + `limit<=0`=full) + `Code.gs` (list route owner params). URL không đổi. Confirmed deployed by user. — commit `3c7463e`

**Prev redeploy (2026-06-22):**

| File | Thay đổi chính | Deployed |
|---|---|---|
| `AdminService.gs` | isChampionForTeam_() + submitChampionReview_() + listUseCases_() returns 5 score fields + review_comment in leaderboard mapItem + submitWeeklyUpdate_() (numeric fields TEXT/NUM split, WEEKLY_LOG route) | ✅ 2026-06-22 |
| `Code.gs` | Routes: next-id + 5 user endpoints + champion-review + weekly-update | ✅ 2026-06-18 |
| `UserService.gs` | USERS sheet, normalizeUser_(), validateUserLogin_(), syncUsersFromMasterData_(); fix champion role save | ✅ 2026-06-18 |
| `Config.gs` | SHEETS.USERS + USERS_HEADERS + SHEETS.WEEKLY_LOG + usernames ADMIN_EMAILS | ✅ 2026-06-22 |
| `Utils.gs` | sanitizeStr_ + toSheetValue_() + findRowByField_() + USERS case | ✅ 2026-06-18 |
| `UseCaseService.gs` | _assignUseCaseId_() + single-read update + JSON_Backup cap + _getAllUseCaseIds_() N×1 column read | ✅ 2026-06-22 |
| `LookupService.gs` | Rewrite hoàn toàn | ✅ 2026-06-18 |
| `DashboardService.gs` | record_id + status + owner_name trong recent_submissions | ✅ 2026-06-18 |

**Khởi tạo sau deploy (nếu USERS sheet chưa có):**
```
GAS_URL?action=user-init&admin_email=tuantt4
```
Rồi Dashboard → tab Người dùng → **Đồng bộ từ UC** → import owners từ MASTER_DATA.

| Feature | Status | Notes |
|---|---|---|
| createUseCase | ✅ | Live |
| getUseCase | ✅ | Live |
| updateUseCase | ✅ | Live |
| listUseCases | ✅ | Live |
| approveUseCase | ✅ | Confirmed working |
| rejectUseCase | ✅ | Confirmed working |
| duplicateCheck | ✅ | Live |
| lookupData | ✅ | Live |
| dashboard API | ✅ | Live |
| user-login / users / user-upsert / user-sync | ✅ | Deployed 2026-06-18 |
| champion-review | ✅ | Deployed 2026-06-18 |
| weekly-update / weekly-log | ✅ | Deployed 2026-06-22 — submitWeeklyUpdate_ (TEXT/NUM split, WEEKLY_LOG append) + getWeeklyLog_ (timeline history). **v3.14.0 (2026-07-31):** submitWeeklyUpdate_ phát hiện milestone (stage/nâng điểm) → gate Stage/điểm pending |
| milestone-list / approve / reject | ✅ | NEW v3.14.0 (2026-07-31) — listMilestones_(filter) join owner/team; approveMilestone_ áp Stage/điểm + re-score; rejectMilestone_ (bắt buộc lý do). Admin-only |
| Authentication | ❌ | Username-based FE only, no real auth (SEC-01) |

## Auth Architecture Notes (v3.10.2)

**Roles:** `admin` | `champion` (new 2026-06-17) | `user`

- **Login:** Async — gọi GAS `?action=user-login` lấy role từ USERS sheet; fallback về local nếu GAS offline
- **Role resolution priority:** USERS sheet (Active=TRUE) → `APP_CONFIG.ADMIN_EMAILS` (admin fallback) → `APP_CONFIG.CHAMPION_USERS` (champion fallback)
- **Admin list:** GAS USERS sheet (Role=admin) → `Config.gs` ADMIN_EMAILS → `config/env.js` ADMIN_EMAILS
- **Champion detection:** GAS USERS sheet (Role=champion, Active=TRUE, Team=<team>) → `APP_CONFIG.CHAMPION_USERS` (FE-only fallback list, currently `[]`)
- **Session:** sessionStorage `ai_user_session` = `{email: username, displayName, role, team, loginAt}`
- **Page access matrix:**
  - `dashboard.html` — all logged-in users (admin: full tabs; user: My/Explore/KPI)
  - `users.html` — admin only
  - `review-queue.html` — admin OR champion
- **Champion team scope:** `review-queue.js _filter()` compares `uc.team.toLowerCase() === user.team.toLowerCase()`; GAS also enforces in `isChampionForTeam_()`
- **Owner fields:** Auto-filled from session on register; readonly after fill
- **CAVEAT:** Khi GAS offline, fallback local không check `Active=FALSE` → deactivated user vẫn login được (USER-OFFLINE-01 in TECH_DEBT)

## Scoring Architecture (v3.10.2)

**Total = 100pt:**
- Auto Score (70pt max): Efficiency 20 + Adoption 20 + Reuse 20 + Frequency 15 + Docs 5
- Manual Score (30pt max): Quality 10 (champion) + Business_Value 10 + Innovation 10

**Rank thresholds:** ≥85 TOP_PERFORMER (#7B2CBF) · ≥70 STRONG_CONTRIBUTOR (#4CAF50) · ≥50 AVERAGE (#F6B100) · <50 BOTTOM_PERFORMER (#F44336)

**Self-assessment flow:**
1. User fills wizard → adjusts BV + Innovation sliders (0–10, default 5)
2. Register.html preview shows live score (Quality=0 since unknown)
3. Sliders submitted with UC payload → stored on MASTER sheet
4. Champion opens review panel → sets Quality/BV/Innovation sliders → submits
5. GAS `submitChampionReview_()` calls `scoreUseCase_()` → overwrites Total_Score + Rank_Category

## Data Layer — ✅ Unchanged
Google Sheets structure unchanged. API contract (field names) unchanged. localStorage key unchanged.

## CSS Design System (v3.0.0)

**Primary:** `#7B2CBF` (purple) — Google Blue eliminated  
**Sidebar gradient:** `linear-gradient(180deg, #7B2CBF 0%, #6622B4 100%)`  
**Card radius:** 20px | **Button/Input radius:** 12px | **Shadow:** `0 2px 10px rgba(0,0,0,.03)`

Key tokens (all in `variables.css`):
```
--color-primary:         #7B2CBF
--sidebar-gradient:      linear-gradient(180deg, #7B2CBF 0%, #6622B4 100%)
--color-bg:              #F5F5F7
--color-surface:         #FFFFFF
--color-border:          #E9E9EF
--color-text:            #1F1F2C
--color-text-secondary:  #6D6D7A
--color-text-muted:      #A4A4B2
--radius-md:             12px   (buttons, inputs)
--radius-xl:             20px   (cards, modals)
--shadow-card:           0 2px 10px rgba(0,0,0,.03)
--sidebar-width:         252px
```

## Layout Architecture (v3.0.0)
| Page | Layout | Sidebar |
|---|---|---|
| `dashboard.html` | `.app-layout` → sidebar + topbar | ✅ Yes (252px purple) — Pattern A |
| `users.html` | `.app-layout` → sidebar + topbar | ✅ Yes — Pattern A (fixed v3.10.3) |
| `review-queue.html` | `.app-layout` → sidebar + topbar | ✅ Yes — Pattern A (fixed v3.10.3) |
| `leaderboard.html` | `.app-layout` → sidebar + topbar | ✅ Yes — Pattern A |
| `weekly-update.html` | `.app-layout` → sidebar + topbar | ✅ Yes — Pattern A |
| `manager-review.html` | `.app-layout` → sidebar + topbar | ✅ Yes — Pattern A (fixed NAV-01 2026-06-22) |
| `index.html` | `.portal-header` + `.portal-main` | ❌ Top-header only |
| `register.html` | `.app-header` + `.app-container` | ❌ Top-header only |
| `login.html` | `.login-page` centered card | ❌ Auth page |

**Sidebar Pattern A (chuẩn — tất cả pages phải tuân theo):**
- `<aside aria-label="Điều hướng chính">` → `<a href="index.html" class="sidebar-brand">` → `.sidebar-brand-logo` + `.sidebar-brand-text` (name: "Bình dân hóa AI", sub: "TT SPTD")
- `<nav role="menubar">` → `<span class="sidebar-section-label">Quản lý</span>` trước group đầu tiên
- Topbar: `.topbar-user-chip` / `.topbar-user-avatar` / `.topbar-user-name`
- Inline JS: `AuthService.requireAuth()` (hoặc requireAdmin/requireChampionOrAdmin) + `populateSidebarUser()` + `setupNav()`

Sidebar collapses at **1024px** (off-canvas, `.is-open` toggle).

## Design Docs (new in v3.0)
- `DESIGN_TOKENS.md` — all token values
- `DESIGN_SYSTEM.md` — component HTML patterns + CSS architecture
- `UIUX_SYSTEM.md` — design philosophy, anti-patterns
- `LAYOUT_SYSTEM.md` — layout diagram + spacing rules
- `THEME_ARCHITECTURE.md` — token inheritance model, dark mode readiness
- `RESPONSIVE_GUIDE.md` — breakpoint table + sidebar behavior
- `COMPONENT_GUIDELINES.md` — copy-paste patterns for each component
- `CHANGELOG_UI_REFACTOR.md` — full delta of this refactor
