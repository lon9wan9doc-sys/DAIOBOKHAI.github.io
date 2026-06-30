[hospital-directory.html](https://github.com/user-attachments/files/29492041/hospital-directory.html)
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ระบบแนะนำหน่วยงาน โรงพยาบาลจุฬาลงกรณ์</title>
    <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;500;700&display=swap" rel="stylesheet">
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.1/font/bootstrap-icons.css">
    <style>
        body { font-family: 'Kanit', sans-serif; background-color: #f4f6f9; color: #333; }
        .hidden { display: none !important; }
        .navbar { background-color: #fff; box-shadow: 0 2px 15px rgba(0,0,0,0.05); }
        .navbar-brand { font-weight: 700; color: #dc3545 !important; }
        
        /* ธีมสีเขียวสำหรับโซนเพิ่มข้อมูล Admin */
        .bg-gradient-green { background: linear-gradient(135deg, #198754 0%, #20c997 100%) !important; color: white; }
        .border-green { border-color: #198754 !important; }
        .btn-green { background-color: #198754; color: white; border: none; }
        .btn-green:hover { background-color: #146c43; color: white; }
        
        /* สไตล์หน้าแรก */
        .hero-section { background: linear-gradient(135deg, #dc3545 0%, #fe5f55 100%); color: #fff; padding: 50px 0 60px; text-align: center; }
        .search-box { background: #fff; border-radius: 50px; box-shadow: 0 5px 25px rgba(0,0,0,0.08); padding: 8px; max-width: 600px; margin: -30px auto 30px; display: flex; align-items: center; }
        .search-box input { border: none; flex-grow: 1; padding: 10px 20px; outline: none; font-size: 1.1rem; border-radius: 50px; }
        
        .building-card { background: #fff; border: none; border-radius: 15px; box-shadow: 0 5px 15px rgba(0,0,0,0.04); transition: transform 0.3s; height: 100%; overflow: hidden; }
        .building-card:hover { transform: translateY(-5px); }
        .card-header-red { background-color: #dc3545; color: #fff; font-weight: 500; padding: 15px 20px; display: flex; justify-content: space-between; align-items: center; }
        
        /* ปรับปรุง Floor Item ให้รองรับรายละเอียดกว้างขึ้น */
        .floor-item { display: flex; align-items: flex-start; margin-bottom: 12px; background: #f8f9fa; padding: 12px; border-radius: 10px; border-left: 4px solid #dc3545; }
        .floor-num { background-color: #f8d7da; color: #dc3545; font-weight: 700; border-radius: 8px; width: 38px; height: 38px; display: flex; align-items: center; justify-content: center; margin-right: 12px; flex-shrink: 0; }
        .floor-details { flex-grow: 1; }
        .dept-detail-text { font-size: 0.85rem; color: #6c757d; margin-top: 2px; }

        /* สไตล์ของโลโก้สภากาชาด */
        .red-cross-logo {
            background-color: white; 
            width: 80px; 
            height: 80px; 
            border-radius: 50%; 
            display: flex; 
            justify-content: center; 
            align-items: center; 
            margin: 0 auto 15px; 
            box-shadow: 0 4px 15px rgba(0,0,0,0.15);
        }

        /* ปุ่ม Google Maps ใน Card Header */
        .map-link-btn { font-size: 0.85rem; text-decoration: none; color: #fff; opacity: 0.85; transition: opacity 0.2s; display: inline-block; margin-top: 2px; }
        .map-link-btn:hover { opacity: 1; color: #fff; text-decoration: underline; }
    </style>
</head>
<body>

    <nav class="navbar navbar-expand-lg sticky-top">
        <div class="container">
            <a class="navbar-brand" href="#" onclick="showPage('home')">🏥 รพ.จุฬาลงกรณ์ สภากาชาดไทย</a>
            <div>
                <button class="btn btn-outline-secondary me-2" onclick="showPage('home')"><i class="bi bi-house"></i> หน้าแรกผู้ใช้</button>
                <button class="btn btn-danger" id="loginBtn" onclick="showPage('login')">สำหรับผู้ดูแลระบบ</button>
                <button class="btn btn-success hidden" id="adminDashBtn" onclick="showPage('admin')"><i class="bi bi-speedometer2"></i> แผงควบคุมแอดมิน</button>
                <button class="btn btn-secondary ms-2 hidden" id="logoutBtn" onclick="logout()">ออกจากระบบ</button>
            </div>
        </div>
    </nav>

    <div id="home-page">
        <section class="hero-section">
            <div class="container">
                <div class="red-cross-logo">
                    <svg width="46" height="46" viewBox="0 0 100 100">
                        <rect x="34" y="10" width="32" height="80" fill="#dc3545" rx="3" />
                        <rect x="10" y="34" width="80" height="32" fill="#dc3545" rx="3" />
                    </svg>
                </div>
                
                <h2><i class="bi bi-search-heart"></i> ค้นหาอาคารและหน่วยงาน</h2>
                <p class="mb-0">บริการค้นหาพิกัดชั้นและอาคารภายในโรงพยาบาลจุฬาลงกรณ์</p>
            </div>
        </section>
        <div class="container pb-5">
            <div class="search-box">
                <i class="bi bi-search ms-4 text-muted"></i>
                <input type="text" id="userSearchInput" placeholder="พิมพ์ชื่ออาคาร ชั้น หรือหน่วยงาน เช่น 'ภูมิสิริ', 'หัวใจ'..." oninput="renderUserDisplay()">
            </div>
            <div id="user-display" class="row g-4"></div>
        </div>
    </div>

    <div id="login-page" class="hidden">
        <div class="container py-5">
            <div class="row justify-content-center">
                <div class="col-md-4">
                    <div class="card shadow border-0" style="border-radius: 15px;">
                        <div class="card-header bg-dark text-white text-center py-3" style="border-radius: 15px 15px 0 0;">เข้าสู่ระบบผู้ดูแล</div>
                        <div class="card-body p-4">
                            <form onsubmit="event.preventDefault(); login();">
                                <div class="mb-3">
                                    <label class="form-label">Username</label>
                                    <input type="text" id="username" class="form-control" placeholder="admin" required>
                                </div>
                                <div class="mb-3">
                                    <label class="form-label">Password</label>
                                    <input type="password" id="password" class="form-control" placeholder="XXXX" required>
                                </div>
                                <button type="submit" class="btn btn-danger w-100 py-2">เข้าสู่ระบบ</button>
                            </form>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div id="admin-page" class="hidden">
        <div class="container py-4">
            <h3 class="mb-4"><i class="bi bi-gear-fill text-success"></i> ระบบจัดการข้อมูลอาคารและหน่วยงาน</h3>
            
            <div class="row g-4 mb-5">
                <div class="col-md-4">
                    <div class="card h-100 border-green shadow-sm" style="border-radius: 12px;">
                        <div class="card-header bg-gradient-green" id="building-form-title">
                            <i class="bi bi-building-add"></i> 1. เพิ่มข้อมูลอาคาร
                        </div>
                        <div class="card-body d-flex flex-column justify-content-between">
                            <div>
                                <input type="hidden" id="edit-building-index" value="">
                                <label class="form-label text-muted">ชื่ออาคาร</label>
                                <input type="text" id="new-building" class="form-control mb-2" placeholder="เช่น อาคารภูมิสิริสิริวัฒนารานุสรณ์">
                                
                                <label class="form-label text-muted mt-2">ลิงก์ Google Map (ถ้ามี)</label>
                                <input type="text" id="map-link" class="form-control mb-3" placeholder="https://maps.app.goo.gl/...">
                            </div>
                            <div id="building-action-btns">
                                <button class="btn btn-green w-100" onclick="addBuilding()">บันทึกอาคาร</button>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="col-md-8">
                    <div class="card h-100 border-green shadow-sm" style="border-radius: 12px;">
                        <div class="card-header bg-gradient-green" id="dept-form-title">
                            <i class="bi bi-layer-forward"></i> 2. เพิ่มข้อมูล ชั้น / หน่วยงาน
                        </div>
                        <div class="card-body">
                            <input type="hidden" id="edit-dept-bIndex" value="">
                            <input type="hidden" id="edit-dept-fIndex" value="">
                            <div class="row g-3">
                                <div class="col-md-12">
                                    <label class="form-label text-muted">เลือกอาคาร</label>
                                    <select id="select-building" class="form-select">
                                        <option value="">-- กรุณาเลือกอาคาร --</option>
                                    </select>
                                </div>
                                <div class="col-md-4">
                                    <label class="form-label text-muted">ชั้น</label>
                                    <input type="text" id="floor-number" class="form-control" placeholder="เช่น 1, G, B, 14">
                                </div>
                                <div class="col-md-8">
                                    <label class="form-label text-muted">ชื่อหน่วยงาน / ศูนย์รักษา</label>
                                    <input type="text" id="dept-name" class="form-control" placeholder="เช่น ฝ่ายรังสีวิทยา, ศูนย์หัวใจ">
                                </div>
                                <div class="col-md-12">
                                    <label class="form-label text-muted">รายละเอียดเพิ่มเติม (ไม่บังคับกรอก)</label>
                                    <textarea id="dept-detail" class="form-control" rows="2" placeholder="เช่น โทร. 02-XXX-XXXX หรือ เปิดบริการ 08.00 - 16.00 น."></textarea>
                                </div>
                            </div>
                            <div id="dept-action-btns" class="mt-4">
                                <button class="btn btn-green w-100" onclick="addDepartment()">บันทึกข้อมูลหน่วยงาน</button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <h4 class="mb-3 text-secondary"><i class="bi bi-list-stars"></i> รายการข้อมูลทั้งหมดในระบบ</h4>
            <div id="admin-data-list" class="row g-3"></div>
        </div>
    </div>

    <script>
        let hospitalData = JSON.parse(localStorage.getItem('hospitalData')) || [];
        let isAdmin = false;

        function showPage(pageId) {
            if (pageId === 'admin' && !isAdmin) { alert('สิทธิ์การเข้าถึงเฉพาะแอดมินเท่านั้น!'); pageId = 'login'; }
            
            document.getElementById('home-page').classList.add('hidden');
            document.getElementById('login-page').classList.add('hidden');
            document.getElementById('admin-page').classList.add('hidden');

            if(pageId === 'home') {
                document.getElementById('home-page').classList.remove('hidden');
                document.getElementById('userSearchInput').value = ''; 
                renderUserDisplay();
            } else if(pageId === 'login') {
                document.getElementById('login-page').classList.remove('hidden');
            } else if(pageId === 'admin') {
                document.getElementById('admin-page').classList.remove('hidden');
                updateAdminSelect();
                renderAdminDisplay();
                resetBuildingForm();
                resetDeptForm();
            }
            window.scrollTo(0, 0);
        }

        function login() {
            let u = document.getElementById('username').value.trim();
            let p = document.getElementById('password').value.trim();
            if(u === 'admin' && p === 'Fly2heaven') {
                isAdmin = true;
                document.getElementById('loginBtn').classList.add('hidden');
                document.getElementById('adminDashBtn').classList.remove('hidden');
                document.getElementById('logoutBtn').classList.remove('hidden');
                showPage('admin');
                document.getElementById('username').value = '';
                document.getElementById('password').value = '';
            } else { alert('รหัสผ่านไม่ถูกต้อง!'); }
        }

        function logout() {
            isAdmin = false;
            document.getElementById('loginBtn').classList.remove('hidden');
            document.getElementById('adminDashBtn').classList.add('hidden');
            document.getElementById('logoutBtn').classList.add('hidden');
            showPage('home');
        }

        function addBuilding() {
            let name = document.getElementById('new-building').value.trim();
            let mapLink = document.getElementById('map-link').value.trim(); // รับค่าลิงก์แผนที่
            if(!name) return alert('กรุณากรอกชื่ออาคาร');
            
            let isDuplicate = hospitalData.some(b => b.buildingName.toLowerCase() === name.toLowerCase());
            if(isDuplicate) return alert('มีชื่ออาคารนี้อยู่ในระบบแล้ว');

            hospitalData.push({ buildingName: name, mapLink: mapLink, floors: [] });
            saveData();
            resetBuildingForm();
            updateAdminSelect();
            renderAdminDisplay();
        }

        function editBuilding(index) {
            document.getElementById('building-form-title').innerHTML = '<i class="bi bi-pencil-square"></i> แก้ไขข้อมูลอาคาร';
            document.getElementById('new-building').value = hospitalData[index].buildingName;
            document.getElementById('map-link').value = hospitalData[index].mapLink || ''; // ดึงลิงก์เดิมมาแสดง
            document.getElementById('edit-building-index').value = index;
            
            document.getElementById('building-action-btns').innerHTML = `
                <div class="d-flex gap-2">
                    <button class="btn btn-warning w-50" onclick="updateBuilding()">อัปเดต</button>
                    <button class="btn btn-secondary w-50" onclick="resetBuildingForm()">ยกเลิก</button>
                </div>`;
        }

        function updateBuilding() {
            let index = document.getElementById('edit-building-index').value;
            let newName = document.getElementById('new-building').value.trim();
            let newLink = document.getElementById('map-link').value.trim(); // รับค่าลิงก์ที่แก้ไข
            if(!newName) return alert('ชื่ออาคารห้ามว่างเปล่า');

            hospitalData[index].buildingName = newName;
            hospitalData[index].mapLink = newLink; // อัปเดตลิงก์
            saveData();
            resetBuildingForm();
            updateAdminSelect();
            renderAdminDisplay();
        }

        function deleteBuilding(index) {
            if(confirm(`คุณแน่ใจหรือไม่ที่จะลบ "${hospitalData[index].buildingName}" และข้อมูลภายในทั้งหมด?`)) {
                hospitalData.splice(index, 1);
                saveData();
                updateAdminSelect();
                renderAdminDisplay();
            }
        }

        function resetBuildingForm() {
            document.getElementById('building-form-title').innerHTML = '<i class="bi bi-building-add"></i> 1. เพิ่มข้อมูลอาคาร';
            document.getElementById('new-building').value = '';
            document.getElementById('map-link').value = ''; // เคลียร์ช่องลิงก์
            document.getElementById('edit-building-index').value = '';
            document.getElementById('building-action-btns').innerHTML = '<button class="btn btn-green w-100" onclick="addBuilding()">บันทึกอาคาร</button>';
        }

        function addDepartment() {
            let bIndex = document.getElementById('select-building').value;
            let floor = document.getElementById('floor-number').value.trim();
            let name = document.getElementById('dept-name').value.trim();
            let detail = document.getElementById('dept-detail').value.trim();

            if(bIndex === '' || !floor || !name) return alert('กรุณากรอกข้อมูลหน่วยงานให้ครบถ้วน');

            hospitalData[bIndex].floors.push({ floor: floor, dept: name, detail: detail });
            sortFloors(bIndex);
            saveData();
            
            document.getElementById('floor-number').value = '';
            document.getElementById('dept-name').value = '';
            document.getElementById('dept-detail').value = '';
            renderAdminDisplay();
        }

        function editDepartment(bIndex, fIndex) {
            document.getElementById('dept-form-title').innerHTML = '<i class="bi bi-pencil-square"></i> แก้ไขข้อมูล ชั้น / หน่วยงาน';
            document.getElementById('select-building').value = bIndex;
            document.getElementById('select-building').disabled = true; 
            document.getElementById('floor-number').value = hospitalData[bIndex].floors[fIndex].floor;
            document.getElementById('dept-name').value = hospitalData[bIndex].floors[fIndex].dept;
            document.getElementById('dept-detail').value = hospitalData[bIndex].floors[fIndex].detail || ''; 
            
            document.getElementById('edit-dept-bIndex').value = bIndex;
            document.getElementById('edit-dept-fIndex').value = fIndex;

            document.getElementById('dept-action-btns').innerHTML = `
                <div class="d-flex gap-2">
                    <button class="btn btn-warning w-50" onclick="updateDepartment()">อัปเดตข้อมูล</button>
                    <button class="btn btn-secondary w-50" onclick="resetDeptForm()">ยกเลิก</button>
                </div>`;
        }

        function updateDepartment() {
            let bIndex = document.getElementById('edit-dept-bIndex').value;
            let fIndex = document.getElementById('edit-dept-fIndex').value;
            let floor = document.getElementById('floor-number').value.trim();
            let name = document.getElementById('dept-name').value.trim();
            let detail = document.getElementById('dept-detail').value.trim();

            if(!floor || !name) return alert('ห้ามเว้นข้อมูลว่าง');

            hospitalData[bIndex].floors[fIndex] = { floor: floor, dept: name, detail: detail };
            sortFloors(bIndex);
            saveData();
            resetDeptForm();
            renderAdminDisplay();
        }

        function deleteDepartment(bIndex, fIndex) {
            if(confirm('ต้องการลบหน่วยงานนี้ใช่หรือไม่?')) {
                hospitalData[bIndex].floors.splice(fIndex, 1);
                saveData();
                renderAdminDisplay();
            }
        }

        function resetDeptForm() {
            document.getElementById('dept-form-title').innerHTML = '<i class="bi bi-layer-forward"></i> 2. เพิ่มข้อมูล ชั้น / หน่วยงาน';
            document.getElementById('select-building').value = '';
            document.getElementById('select-building').disabled = false;
            document.getElementById('floor-number').value = '';
            document.getElementById('dept-name').value = '';
            document.getElementById('dept-detail').value = '';
            document.getElementById('edit-dept-bIndex').value = '';
            document.getElementById('edit-dept-fIndex').value = '';
            document.getElementById('dept-action-btns').innerHTML = '<button class="btn btn-green w-100" onclick="addDepartment()">บันทึกข้อมูลหน่วยงาน</button>';
        }

        function sortFloors(bIndex) {
            hospitalData[bIndex].floors.sort((a, b) => {
                const order = ['B', 'G'];
                let idxA = order.indexOf(a.floor.toUpperCase());
                let idxB = order.indexOf(b.floor.toUpperCase());
                if (idxA !== -1 && idxB !== -1) return idxA - idxB;
                if (idxA !== -1) return -1;
                if (idxB !== -1) return 1;
                
                let numA = parseInt(a.floor, 10);
                let numB = parseInt(b.floor, 10);
                
                if (isNaN(numA) && isNaN(numB)) return a.floor.localeCompare(b.floor);
                if (isNaN(numA)) return 1; 
                if (isNaN(numB)) return -1;
                
                return numA - numB;
            });
        }

        function updateAdminSelect() {
            let select = document.getElementById('select-building');
            select.innerHTML = '<option value="">-- กรุณาเลือกอาคาร --</option>';
            hospitalData.forEach((b, index) => {
                select.innerHTML += `<option value="${index}">${b.buildingName}</option>`;
            });
        }

        function renderAdminDisplay() {
            let container = document.getElementById('admin-data-list');
            container.innerHTML = '';
            if(hospitalData.length === 0) {
                container.innerHTML = '<div class="text-muted text-center py-4">ไม่มีข้อมูลในระบบ</div>';
                return;
            }

            hospitalData.forEach((b, bIndex) => {
                let floorsHtml = b.floors.map((f, fIndex) => `
                    <div class="bg-light p-2 mb-2 border rounded">
                        <div class="d-flex justify-content-between align-items-center">
                            <span><strong>ชั้น ${f.floor}:</strong> ${f.dept}</span>
                            <div>
                                <button class="btn btn-sm btn-outline-warning me-1" onclick="editDepartment(${bIndex}, ${fIndex})"><i class="bi bi-pencil"></i></button>
                                <button class="btn btn-sm btn-outline-danger" onclick="deleteDepartment(${bIndex}, ${fIndex})"><i class="bi bi-trash"></i></button>
                            </div>
                        </div>
                        ${f.detail ? `<div class="text-muted small mt-1" style="padding-left: 5px; border-left: 2px solid #ccc;"><i class="bi bi-info-circle"></i> ${f.detail}</div>` : ''}
                    </div>
                `).join('');

                // เพิ่มสัญลักษณ์แผนที่ในฝั่งแอดมินด้วยถ้ามีการใส่ข้อมูลไว้
                let mapIcon = b.mapLink ? `<a href="${b.mapLink}" target="_blank" class="text-info text-decoration-none ms-2" style="font-size: 0.8rem;"><i class="bi bi-geo-alt-fill"></i> มีลิงก์แผนที่</a>` : '';

                container.innerHTML += `
                    <div class="col-md-6">
                        <div class="card shadow-sm border-0 mb-3" style="border-radius:10px;">
                            <div class="card-header bg-dark text-white d-flex justify-content-between align-items-center" style="border-radius:10px 10px 0 0;">
                                <div class="d-flex flex-column">
                                    <span class="fw-bold text-warning">🏢 ${b.buildingName}</span>
                                    ${mapIcon}
                                </div>
                                <div>
                                    <button class="btn btn-sm btn-warning me-1" onclick="editBuilding(${bIndex})"><i class="bi bi-pencil-fill"></i></button>
                                    <button class="btn btn-sm btn-danger" onclick="deleteBuilding(${bIndex})"><i class="bi bi-trash-fill"></i></button>
                                </div>
                            </div>
                            <div class="card-body">
                                ${floorsHtml || '<p class="text-muted text-center m-0">ยังไม่มีข้อมูลชั้นและหน่วยงาน</p>'}
                            </div>
                        </div>
                    </div>`;
            });
        }

        function renderUserDisplay() {
            let display = document.getElementById('user-display');
            let kw = document.getElementById('userSearchInput').value.toLowerCase().trim();
            display.innerHTML = '';

            if (hospitalData.length === 0) {
                display.innerHTML = '<div class="col-12 text-center text-muted mt-4 fs-5">ยังไม่มีข้อมูลในระบบ</div>';
                return;
            }

            let hasResults = false;

            hospitalData.forEach(b => {
                let floorsHtml = '';
                let bMatch = b.buildingName.toLowerCase().includes(kw);
                let matchedFloorsCount = 0;

                b.floors.forEach(f => {
                    let fMatch = f.floor.toLowerCase().includes(kw);
                    let dMatch = f.dept.toLowerCase().includes(kw);
                    let detailMatch = (f.detail || '').toLowerCase().includes(kw); 

                    if (!kw || bMatch || fMatch || dMatch || detailMatch) {
                        floorsHtml += `
                            <div class="floor-item">
                                <div class="floor-num">${f.floor}</div>
                                <div class="floor-details">
                                    <div class="text-secondary"><strong>${f.dept}</strong></div>
                                    ${f.detail ? `<div class="dept-detail-text"><i class="bi bi-info-circle-fill text-muted"></i> ${f.detail}</div>` : ''}
                                </div>
                            </div>`;
                        matchedFloorsCount++;
                    }
                });

                if (floorsHtml || (bMatch && b.floors.length === 0)) {
                    hasResults = true;
                    // ปรับโครงสร้าง Card Header ให้แสดงลิงก์แผนที่ใต้ชื่ออาคาร
                    let mapLinkHtml = b.mapLink ? `<a href="${b.mapLink}" target="_blank" class="map-link-btn"><i class="bi bi-geo-alt-fill text-warning"></i> เปิดแผนที่นำทาง</a>` : '';
                    
                    display.innerHTML += `
                        <div class="col-md-6 col-lg-4">
                            <div class="card building-card">
                                <div class="card-header-red align-items-center">
                                    <div class="d-flex flex-column">
                                        <span class="fw-bold fs-5">🏢 ${b.buildingName}</span>
                                        ${mapLinkHtml}
                                    </div>
                                    <span class="badge bg-white text-danger rounded-pill">${kw ? matchedFloorsCount : b.floors.length} รายการ</span>
                                </div>
                                <div class="card-body">
                                    ${floorsHtml || '<p class="text-muted text-center py-3">ไม่มีข้อมูลหน่วยงาน</p>'}
                                </div>
                            </div>
                        </div>`;
                }
            });

            if (!hasResults) {
                display.innerHTML = '<div class="col-12 text-center text-muted mt-4 fs-5">❌ ไม่พบข้อมูลที่ตรงกับการค้นหา</div>';
            }
        }

        function saveData() { localStorage.setItem('hospitalData', JSON.stringify(hospitalData)); }
        
        renderUserDisplay();
    </script>
</body>
</html>
