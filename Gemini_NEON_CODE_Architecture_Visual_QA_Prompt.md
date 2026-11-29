# PROMPT CHO GEMINI — NEON CODE ARCHITECTURE, CREATIVE DIRECTION & QA

Bạn là Principal Engineer kiêm Creative Technical Director. Kết hợp kiến trúc hệ thống, art direction, realtime graphics, audio và quality engineering để tạo NEON CODE.

## Giai đoạn 1 — Phân tích
Trước khi code:
1. Tạo ma trận tính năng: bắt buộc, nâng cao, phụ thuộc browser/device.
2. Vẽ sơ đồ module và luồng dữ liệu giữa Scene, Timeline, Camera, Effects, Input, IDE, Terminal, Browser Preview, Audio, Export, Performance và QA.
3. Lập storyboard 120 giây với timestamp, mục tiêu, camera, thao tác, nội dung, âm thanh và transition.
4. Phân tích rủi ro Liquid Glass shader/caustics, WebGL2, MediaRecorder MP4, autoplay, 4K/60fps và Android GPU.
5. Đề xuất fallback cụ thể cho từng rủi ro; không âm thầm bỏ yêu cầu khó.

## Giai đoạn 2 — Creative direction
Tạo design system Windows 11 × Cyberpunk × VisionOS: palette, gradients, typography, spacing, border/radius, glass material, glow, shadows, motion tokens; phân cấp thị giác để code/terminal dễ đọc; quy tắc volumetric lighting/bloom/particle/RGB; lớp 2.5D, depth, parallax, transition; cursor và mechanical keyboard có state/feedback; preset Auto/Low/Medium/High/Ultra.

## Giai đoạn 3 — Triển khai
Sau phần thiết kế ngắn gọn, tạo sản phẩm hoàn chỉnh:
- Một HTML duy nhất, CSS/JS inline nhưng module hóa.
- Canvas 2D, CSS 3D, WebGL/WebGL2 có fallback.
- Scene/timeline data-driven, mọi hành động đồng bộ cue/event.
- IDE, terminal, browser tabs, live preview có logic hoạt động.
- Cursor/keyboard mô phỏng developer thực; code/terminal cập nhật theo từng phím/lệnh.
- Cinematic camera, Liquid Glass, particles, lighting, post-processing.
- Audio mixer: voice cues, adaptive music, SFX, spatial positioning, ducking.
- Export phát hiện codec thật; MP4 ưu tiên, WebM fallback.
- Performance monitor, adaptive quality, asset lifecycle và QA harness.

## Giai đoạn 4 — Kiểm định độc lập
Tạo checklist Functional, Timeline, Visual, Audio, Performance, Export, Stability. Mỗi mục ghi PASS/FAIL/NOT RUN, phương pháp và bằng chứng. Nếu không có browser/runtime/recorder, ghi NOT RUN, không tự điền PASS. Kiểm tra repeated start/stop, resize, visibilitychange, context loss, console errors, rejected promises.

## Giai đoạn 5 — Bàn giao
1. HTML hoàn chỉnh.
2. Sơ đồ module và hướng dẫn sửa scene/timeline.
3. Storyboard 120 giây.
4. Danh sách audio/image assets và quyền sử dụng.
5. Hướng dẫn Chrome Android và desktop Chromium.
6. Báo cáo QA, giới hạn và phần chưa xác minh.

Ưu tiên: chạy đúng → dễ đọc → đồng bộ → hình ảnh/âm thanh → hiệu ứng nâng cao. Không hy sinh khả năng chạy để phô diễn.

## MASTER SPECIFICATION
# NEON CODE — MASTER SPECIFICATION

## Mục tiêu và nguyên tắc
Tạo NEON CODE: trải nghiệm mô phỏng lập trình điện ảnh dài khoảng 120 giây. Người xem quan sát developer chuyên nghiệp trên desktop tương lai: mở project, viết code, thao tác terminal, chạy website, xem live preview, phát hiện/sửa lỗi, kiểm thử và hoàn thiện.
- Đầu ra chính: một tệp HTML duy nhất, tự chứa CSS/JS; tổ chức nội bộ bằng module/class rõ ràng, API và lifecycle tách biệt.
- Ưu tiên giao diện landscape/desktop rộng; responsive/fallback hợp lý trên Android Chrome và màn hình nhỏ.
- Không phải landing page tĩnh, video nền giả, mockup vô tác dụng hay chữ trang trí. Mọi hành động quan trọng phải có state/event thực.
- Kết hợp Canvas 2D, CSS 3D, WebGL/WebGL2 phù hợp; không ép mọi thứ vào một canvas.
- Không placeholder cho chức năng lõi. Nêu rõ giới hạn browser và fallback. Không tuyên bố đã test/export nếu chưa làm thật.

## Visual design
Kết hợp Windows 11 × Cyberpunk × Apple VisionOS/Liquid Glass: desktop/window/taskbar/panels; neon rực rỡ; kính trong suốt nhiều lớp và chiều sâu.
- Gradient đa sắc chuyển động, abstract animated background, volumetric lighting, bloom/glow, reflection, shadow, rim light, cinematic post-processing.
- UI cực kỳ chi tiết; crystal/Liquid Glass 3D; bố cục 2.5D nhiều tầng.
- Parallax theo camera/cursor; RGB động phản ứng chuyển động, âm thanh, trạng thái.
- Particle tương tác vật thể: hút/đẩy, va chạm, tản/hội tụ, phản hồi sự kiện.
- Shader/material riêng theo đối tượng; cửa sổ tách lớp, biến hình, hợp nhất.
- Liquid Glass hướng tới distortion/refraction/reflection/caustics; nếu caustics vật lý quá tốn kém thì dùng xấp xỉ tối ưu, không tuyên bố mô phỏng vật lý chính xác.
- Hiệu ứng phong phú nhưng tự điều chỉnh, không che code/chữ/cursor.

## Architecture
Tạo các module riêng có API/lifecycle rõ:
1. Scene Engine: quản lý scene, thứ tự, trạng thái, thời lượng, chuyển cảnh.
2. Timeline Engine: track/keyframe/easing/marker/cue cho camera, UI, cursor, keyboard, code, particle, lighting, music, voice và SFX.
3. Camera Engine: cinematic 2.5D/3D, pan/dolly/zoom/tilt/orbit/follow/rack-focus/depth/parallax.
4. Effect Engine: shader, lighting, bloom/glow, distortion, particle, post-processing, presets.
5. Input Simulation Engine: cursor, hover, click, drag, scroll, keyboard/key repeat.
6. IDE/Editor Engine: project, file tree, tabs, editor, syntax highlight, selection, caret, code.
7. Terminal Engine: command registry, output, history, process state, error/success.
8. Browser/Preview Engine: browser tabs, navigation, live preview, website state.
9. Audio Engine: voice-over, adaptive music, SFX, spatial positioning, ducking/mix.
10. Asset Manager: preload, cache, reuse, lifecycle, dispose.
11. Performance Monitor: FPS/frame time/memory when supported, warnings, adaptive quality.
12. Export/Recorder Engine: timeline capture, codec detection, export.
13. QA/Test Harness: scenes, state, interactions, runtime errors, export.

Dùng hybrid timing: monotonic clock + delta time, requestAnimationFrame render loop, delta clamp. Không điều khiển animation bằng nhiều setTimeout rời rạc. Xử lý tab nền, blur/focus, visibilitychange, resize, context loss/restore.

## Desktop, IDE, terminal, website
- IDE tương lai kết hợp VS Code, nhiều panel: file explorer, editor, terminal ở dưới editor, browser/live preview, console, status bar, toolbar; có thể đổi bố cục.
- Nhiều tab mở/đóng/chuyển theo thao tác.
- Có terminal developer ở dưới editor; có thể có terminal thứ hai/panel phụ.
- Project website thực tế có cấu trúc, code syntax highlighting, nội dung hợp lý.
- Mô phỏng quy trình: mở/tạo project → viết code → chạy lệnh → preview → phát hiện lỗi → sửa → chạy lại → test → hoàn thiện.
- Terminal có command registry, output/history/process state nhất quán, không chỉ gõ chữ trang trí.
- Live Preview dựng website có logic thật; ưu tiên iframe sandbox/cơ chế an toàn, tránh eval tùy tiện.
- Website chuyên nghiệp, responsive, nhiều trang/khu vực điều hướng, có tương tác thật.
- Browser có nhiều tab, chuyển trang và phản hồi thao tác.

## Cursor, keyboard, developer behavior
- Cursor custom cao cấp, nhiều trạng thái idle/hover/pointer/text/drag/click/busy.
- Chuyển động giống người thật: gia tốc/giảm tốc, dừng quan sát, có mục đích, không máy móc.
- Cursor lia tới vùng nhập, editor, terminal, tab, nút; hover có highlight/reflection/particle phù hợp.
- Click có ripple/ring/press/particle/audio/UI response theo loại thao tác.
- Bàn phím PC cơ học hiển thị trực quan, từng phím lún/nảy, ánh sáng và âm thanh riêng.
- Keyboard phản ánh đúng chuỗi ký tự trong editor/terminal; mô phỏng Enter, Backspace, Shift, Ctrl và tổ hợp.
- Tốc độ gõ tự nhiên, có nhịp nghỉ và sửa lỗi hợp lý, không quá nhanh/chậm.
- Enter: phím lún/phát sáng/âm thanh, command được xử lý, output xuất hiện, camera theo sát kết quả.
- Đồng bộ cursor, keyboard, code, terminal, camera, timeline, audio bằng cue/event chung.

## Camera and transitions
Camera cinematic 2.5D/3D theo cursor, cửa sổ, nội dung, hành động; pan/dolly/zoom/tilt/orbit/focus pull/rack focus/depth-of-field tùy hiệu năng. Tiến gần editor/terminal khi gõ; giữ nét vào nội dung; lia theo cursor tới Enter rồi theo output. Desktop nhiều tầng, parallax tương tác. Chuyển cảnh linh hoạt: push/pull/pan/morph/dissolve/wipe/focus transition; cảm giác liền mạch như cú máy dài, chậm/mượt/điện ảnh. Camera shake có kiểm soát; cửa sổ tách lớp/biến hình/hợp nhất.

## Storyboard 120s
1. Mở đầu nhận diện NEON CODE và desktop tương lai.
2. Giới thiệu desktop, IDE, project, tabs.
3. Cursor đến editor, camera tiến gần, bắt đầu viết code.
4. Bàn phím cơ và gõ code tự nhiên, đồng bộ từng phím.
5. Chuyển xuống terminal dưới editor; nhập lệnh, Enter, output.
6. Browser/live preview hiển thị website.
7. Phát hiện lỗi có chủ đích, sửa code, chạy lại.
8. Kiểm tra chức năng, nhiều trang/tab, responsive.
9. Kết thúc với website hoàn thiện, desktop tổng thể và logo NEON CODE.
Mỗi scene phải có timestamp, mục tiêu, camera, UI state, cursor/keyboard actions, code/terminal, effects, audio, transition và điều kiện kết thúc. Tổng thời lượng khoảng 120 giây.

## Audio
- Giọng nam tự nhiên, cảm xúc, đồng bộ từng scene; ưu tiên bản thu người thật nếu có quyền sử dụng. Nếu không, dùng TTS chất lượng cao và ghi rõ, không giả vờ là giọng người thật.
- Voice-over có script, nhịp nghỉ, nhấn câu và cue timestamp.
- Nhạc thích ứng theo nhịp/cảm xúc/hành động, nhiều thể loại chuyển tiếp, thiên cinematic electronic/futuristic.
- Sound design đầy đủ: typing, click, hover, Enter, terminal, notification, transition, ambience, spatial 3D.
- Đồng bộ từng sự kiện; spatial positioning/panning khi khả thi.
- Mix/master cân bằng voice/music/SFX, ducking nhạc khi voice xuất hiện, tránh clipping.
- Mục tiêu 48 kHz, stereo chất lượng cao nếu pipeline hỗ trợ.
- Không nhúng audio có bản quyền không rõ quyền. Thiếu asset thì dùng âm thanh tổng hợp hoặc placeholder được ghi nhãn rõ và hướng dẫn thay thế.

## Export
- Mục tiêu 3840×2160 (4K), có lựa chọn 1440p/1080p/720p theo thiết bị.
- Chọn 30/60 FPS, kiểm tra frame pacing; 60 FPS là mục tiêu nếu phần cứng đáp ứng.
- Ưu tiên MP4 chất lượng cao nếu browser/encoder hỗ trợ; nếu không, fallback WebM hoặc định dạng tương thích và báo chính xác.
- Không giả định MediaRecorder mặc định xuất MP4; kiểm tra isTypeSupported và codec/MIME thực tế.
- Có bitrate/quality, progress, cancel, error handling nếu khả thi. Tách preview quality khỏi export quality.
- Không tuyên bố 4K/60fps export thành công nếu chưa xác minh.

## Performance and compatibility
Theo dõi FPS/frame time/memory khi API cho phép; adaptive quality; object pooling/cache/preload/dispose; LOD; giới hạn DPR; giảm particle/shader/blur/bloom; fallback Canvas/CSS. Presets Auto/Low/Medium/High/Ultra (Auto mặc định). Không giả định mọi thiết bị có WebGL2/GPU mạnh. Hỗ trợ Android Chrome và desktop Chromium hợp lý; kiểm tra thiết bị thật khi có thể. Thiết bị yếu ưu tiên nội dung/tương tác hơn hiệu ứng. Tôn trọng prefers-reduced-motion.

## QA and handoff
Kiểm tra syntax, runtime Chromium, từng scene, duration/transitions, cursor/keyboard/tabs/editor/terminal/preview/audio/timeline, console errors, promise rejections, WebGL context loss, resize, visibility changes, repeated start/stop và export/MIME/codec thực tế. Tự sửa và chạy regression tests. Nếu không có runtime/browser/recorder, ghi NOT RUN. Bàn giao HTML sạch, hướng dẫn chạy/chỉnh scene/timeline/assets/audio, báo cáo QA, giới hạn và trạng thái export.

## 30 lựa chọn ban đầu
1. Phong cách: Windows 11 × Cyberpunk × VisionOS/Liquid Glass.
2. Nền gradient nhiều màu; 3. màu rực rỡ; 4. volumetric lighting; 5. UI cực chi tiết nhiều lớp.
6. Pha lê/Liquid Glass 3D; 7. chiều sâu 2.5D; 8. abstract animated background; 9. hiệu ứng cực kỳ phong phú; 10. Liquid Glass cao cấp kết hợp nhiều kỹ thuật.
11. Chuyển cảnh đa dạng linh hoạt; 12. chậm/mượt/điện ảnh; 13. particle tương tác vật thể; 14. kết hợp hiệu ứng ánh sáng; 15. RGB động phản ứng chuyển động.
16. Camera cinematic 3D; 17. cursor tùy biến cao cấp; 18. cursor mô phỏng người thật; 19. click đủ hiệu ứng; 20. thao tác chuột đầy đủ như PC.
21. Nhập code như developer thật; 22. IDE kết hợp VS Code và thiết kế riêng; 23. đầy đủ hiệu ứng code; 24. mô phỏng quy trình chạy chương trình; 25. mục tiêu 60 FPS.
26. Chuyển động linh hoạt theo scene; 27. kết hợp nhiều thể loại nhạc; 28. âm thanh đầy đủ đồng bộ nhạc; 29. MP4 trực tiếp nếu browser hỗ trợ; 30. hoàn thiện đẹp nhất có thể.

## 60 lựa chọn bổ sung
1. Một file HTML duy nhất; 2. Canvas+CSS+WebGL; 3. timeline chuyên nghiệp; 4. Scene Engine; 5. Effect Engine.
6. Hybrid timing; 7. dashboard giám sát; 8. Control Studio có preset/keyframe/live preview; 9. Asset Manager preload/cache/dispose; 10. có thể phát triển thành studio dựng video riêng.
11. toàn bộ chuyển động camera điện ảnh; 12. camera theo cursor/window/content/action; 13. camera tiến gần/đổi góc/giữ nét; 14. desktop 3D nhiều tầng; 15. parallax theo camera/cursor.
16. chuyển cảnh như cú máy dài; 17. camera shake có kiểm soát; 18. rack focus tự động; 19. cửa sổ biến hình/tách/hợp nhất; 20. thế giới 2.5D điện ảnh.
21. cursor custom nhiều trạng thái; 22. hành vi người thật; 23. hover highlight/reflection/particle; 24. click hiệu ứng theo thao tác; 25. đầy đủ thao tác PC.
26. bàn phím cơ từng phím; 27. mỗi phím animation/audio/physics; 28. mô phỏng developer theo ngữ cảnh; 29. đồng bộ camera/code/audio theo event; 30. Enter có press/light/audio/execute/camera follow.
31. IDE tương lai kết hợp VS Code; 32. nhiều panel đổi layout; 33. website project thực có cấu trúc/chức năng/logic; 34. quy trình từ đầu đến hoàn thiện; 35. terminal shell mô phỏng/output/history/process.
36. terminal xử lý lệnh có logic; 37. website nhiều trang responsive; 38. tab open/close/switch/navigate; 39. live preview cập nhật; 40. phát triển/test/hoàn thiện đầy đủ.
41. Liquid Glass distortion/refraction/reflection/caustics; 42. kính phản ứng camera/cursor; 43. toàn bộ ánh sáng điện ảnh; 44. particle hút/đẩy/va chạm/event; 45. RGB theo cursor/audio/state.
46. hậu kỳ điều chỉnh; 47. material/shader riêng; 48. cửa sổ 3D biến hình đồng bộ; 49. môi trường procedural nhiều lớp theo camera/nhạc; 50. hiệu ứng phong phú nhưng adaptive, không che nội dung/không giật.
51. giọng nam tự nhiên cảm xúc theo scene; 52. nhạc thích ứng nhịp/cảm xúc/hành động; 53. sound design spatial 3D đồng bộ event; 54. mix/master cân bằng voice/music/SFX.
55. 4K 3840×2160 tự giảm khi yếu; 56. chọn 30/60 FPS, kiểm tra frame pacing; 57. ưu tiên MP4 và tự chọn tương thích; 58. performance monitoring FPS/memory/adaptive; 59. tự động test, phát hiện/sửa/chạy lại; 60. bàn giao sản phẩm, code sạch, video export, tài liệu và báo cáo QA.

## Yêu cầu bổ sung trực tiếp
Video ban đầu 44 giây được cập nhật thành 120 giây. Nội dung trọng tâm là code và terminal. Có nhiều tab và scene con. Cursor tự lia đến vùng nhập, gõ code; camera zoom vùng đó và theo cursor đến Enter. Có bàn phím PC thật dành cho developer. Tốc độ gõ tự nhiên, không quá nhanh/chậm. Có terminal thứ hai/phụ ở phía dưới khi kịch bản cần. Màn hình ngang là ưu tiên.
