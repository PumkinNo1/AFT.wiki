<!DOCTYPE html>
<html>
    <head>
        <base target="_top" />
        <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-1BmE4kWBq78iYhFldvKuhfTAU6auU8tT94WrHftjDbrCEXSU1oBoqyl2QvZ6jIW3" crossorigin="anonymous" />
        <link rel="preconnect" href="https://fonts.googleapis.com" />
        <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
        <link href="https://fonts.googleapis.com/css2?family=Prompt:wght@300&display=swap" rel="stylesheet" />
        <style>
            body {
                font-family: "Prompt", sans-serif;
            }
        </style>
        <link
            rel="stylesheet"
            href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css"
            integrity="sha512-Fo3rlrZj/k7ujTnHg4CGR2D7kSs0v4LLanw2qksYuRlEzO+tcaEPQogQ0KaoGN26/zrn20ImR1DfuLWnOo7aBA=="
            crossorigin="anonymous"
            referrerpolicy="no-referrer"
        />
    </head>
    <body>
        <nav class="navbar navbar-light bg-primary mb-3">
            <div class="container-fluid">
                <a class="navbar-brand text-white" href="#">
                    <img src="https://drive.google.com/uc?view&id=10Ao9wg1uEEw--TsrUvCbj1Zds9TfasND" alt="" width="30" height="30" class="d-inline-block align-text-top" />
                    อวท.วิทยาลัยเทคนิคคูเมือง
                </a>
            </div>
        </nav>
        <div class="container">
            <img src="https://drive.google.com/uc?id=1SmmxHJEgl3PUHjVo5ZOQRWEVmr1BrWin" class="img-fluid" />
            <nav class="navbar navbar-light bg-primary mg-3">
                <div class="container-fluid">
                    <a class="navbar-brand text-white">
                        <h5><i class="far fa-file-alt"></i> สมัครชมรมวิชาชีพ/ชมรมกิจกรรม ปวช. (อวท.06)</h5>
                    </a>
                </div>
            </nav>
            <form id="search-form" onsubmit="save(this)">
                <!-- แถวที่1 -->
                <div class="row g-3 mt-0">
                    <div class="col">
                        <label for="from1" class="form-label"><i class="far fa-calendar-alt"></i> วันที่</label>
                        <input type="text" class="form-control" placeholder="ระบุวันที่กรอกข้อมูล" name="from1" required />
                    </div>
                    <div class="col">
                        <label for="from2" class="form-label"><i class="far fa-calendar-alt"></i> เดือน</label>
                        <select required name="from2" class="form-select" aria-label="Default select example">
                            <option selected disabled value="">เลือกเดือนที่กรอกข้อมูล</option>
                            <option value="มกราคม">มกราคม</option>
                            <option value="กุมภาพันธ์">กุมภาพันธ์</option>
                            <option value="มีนาคม">มีนาคม</option>
                            <option value="เมษายน">เมษายน</option>
                            <option value="พฤษภาคม">พฤษภาคม</option>
                            <option value="มิถุนายน">มิถุนายน</option>
                            <option value="กรกฎาคม">กรกฎาคม</option>
                            <option value="สิงหาคม">สิงหาคม</option>
                            <option value="กันยายน">กันยายน</option>
                            <option value="ตุลาคม">ตุลาคม</option>
                            <option value="พฤศจิกายน">พฤศจิกายน</option>
                            <option value="ธันวาคม">ธันวาคม</option>
                        </select>
                    </div>
                    <div class="col">
                        <label for="from3" class="form-label"><i class="far fa-calendar-alt"></i> ปี (พ.ศ.)</label>
                        <input type="text" class="form-control" placeholder="ปีที่กรอกข้อมูล" required name="from3" />
                    </div>
                </div>
                <!-- แถวที่4 -->
                <div class="row g-3 mt-0">
                    <div class="col">
                        <label for="from4" class="form-label">
                            <i class="fas fa-users"></i> ชมรม<br />
                            <code><i class="fas fa-exclamation-triangle"></i> ปวช.1 สังกัดชมรมลูกเสือวิสามัญเท่านั้น</code>
                        </label>
                        <select required name="from4" class="form-select" aria-label="Default select example">
                            <option selected disabled value="">เลือกชมรมที่อยากสังกัด</option>
                            <option value="วิชาชีพช่างยนต์">วิชาชีพช่างยนต์</option>
                            <option value="วิชาชีพช่างกลโรงงาน">วิชาชีพช่างกลโรงงาน</option>
                            <option value="วิชาชีพช่างไฟฟ้ากำลัง">วิชาชีพช่างไฟฟ้ากำลัง</option>
                            <option value="วิชาชีพช่างอิเล็กทรอนิกส์">วิชาชีพช่างอิเล็กทรอนิกส์</option>
                            <option value="วิชาชีพช่างก่อสร้าง-โยธา">วิชาชีพช่างก่อสร้าง-โยธา</option>
                            <option value="วิชาชีพการบัญชี">วิชาชีพการบัญชี</option>
                            <option value="วิชาชีพคอมพิวเตอร์ธุรกิจ">วิชาชีพคอมพิวเตอร์ธุรกิจ</option>
                            <option value="วิชาชีพเทคโนโลยีสารสนเทศ">วิชาชีพเทคโนโลยีสารสนเทศ</option>
                            <option value="ลูกเสือวิสามัญ">ลูกเสือวิสามัญ</option>
                            <option value="นักศึกษาวิชาทหาร">นักศึกษาวิชาทหาร</option>
                            <option value="To Be Number One">To Be Number One</option>
                            <option value="คุณธรรม">คุณธรรม</option>
                            <option value="ดนตรีและนันทนาการ">ดนตรีและนันทนาการ</option>
                        </select>
                    </div>
                </div>
                <!-- แถวที่2 -->
                <div class="row g-3 mt-0">
                    <div class="col">
                        <label for="from5" class="form-label"><i class="far fa-user"></i> ชื่อ-นามสกุล</label>
                        <input type="text" class="form-control" placeholder="เช่น นายคุณธรรม นำความดี" required name="from5" />
                    </div>
                </div>
                <!-- แถวที่3 -->
                <div class="row g-3 mt-0">
                    <div class="col">
                        <label for="from6" class="form-label"><i class="fas fa-chalkboard"></i> ระดับชั้น</label>
                        <select required name="from6" class="form-select" aria-label="Default select example">
                            <option selected disabled value="">เลือกระดับชั้น</option>
                            <option value="ปวช.1">ปวช.1</option>
                            <option value="ปวช.2">ปวช.2</option>
                            <option value="ปวช.3">ปวช.3</option>
                            <!-- <option value="ปวส.1">ปวส.1</option>
              <option value="ปวส.2">ปวส.2</option> -->
                        </select>
                    </div>
                    <div class="col">
                        <label for="from7" class="form-label"><i class="far fa-address-card"></i> รหัสนักเรียน นักศึกษา</label>
                        <input type="text" class="form-control" placeholder="โปรดกรอกให้ครบ11 ตัว" required name="from7" />
                    </div>
                </div>
                <!-- แถวที่4 -->
                <div class="row g-3 mt-0">
                    <div class="col">
                        <label for="from8" class="form-label"><i class="fas fa-chart-line"></i> สาขาวิชา</label>
                        <select required name="from8" class="form-select" aria-label="Default select example">
                            <option selected disabled value="">เลือกสาขาวิชา</option>
                            <option value="ช่างยนต์">ช่างยนต์</option>
                            <option value="ช่างกลโรงงาน">ช่างกลโรงงาน</option>
                            <option value="ช่างไฟฟ้ากำลัง">ช่างไฟฟ้ากำลัง</option>
                            <option value="ช่างอิเล็กทรอนิกส์">ช่างอิเล็กทรอนิกส์</option>
                            <option value="ช่างก่อสร้าง">ช่างก่อสร้าง</option>
                            <option value="การบัญชี">การบัญชี</option>
                            <option value="คอมพิวเตอร์ธุรกิจ">คอมพิวเตอร์ธุรกิจ</option>
                            <option value="เทคโนโลยีสารสนเทศ">เทคโนโลยีสารสนเทศ</option>
                        </select>
                    </div>
                    <div class="col">
                        <label for="from9" class="form-label"><i class="fas fa-chart-line"></i> สาขางาน</label>
                        <select required name="from9" class="form-select" aria-label="Default select example">
                            <option selected disabled value="">เลือกสาขางาน</option>
                            <option value="ยานยนต์">ยานยนต์</option>
                            <option value="เครื่องมือกล">เครื่องมือกล</option>
                            <option value="ไฟฟ้ากำลัง">ไฟฟ้ากำลัง</option>
                            <option value="อิเล็กทรอนิกส์">อิเล็กทรอนิกส์</option>
                            <option value="ก่อสร้าง">ก่อสร้าง</option>
                            <option value="การบัญชี">การบัญชี</option>
                            <option value="คอมพิวเตอร์ธุรกิจ">คอมพิวเตอร์ธุรกิจ</option>
                            <option value="เทคโนโลยีสารสนเทศ">เทคโนโลยีสารสนเทศ</option>
                        </select>
                    </div>
                </div>
                <!-- แถวที่5 -->
                <div class="row g-3 mt-0">
                    <div class="col">
                        <label for="from10" class="form-label"><i class="fas fa-school"></i> วิทยาลัย</label>
                        <select required name="from10" class="form-select" aria-label="Default select example">
                            <option selected disabled value="">เลือกวิทยาลัย</option>
                            <option value="เทคนิคคูเมือง">เทคนิคคูเมือง</option>
                        </select>
                    </div>
                </div>
                <!-- แถวที่6 -->
                <div class="row g-3 mt-0">
                    <div class="col">
                        <label for="from11" class="form-label"><i class="fas fa-birthday-cake"></i> วันเกิด</label>
                        <input type="text" class="form-control" placeholder="ระบุวันเกิด" required name="from11" />
                    </div>
                    <div class="col">
                        <label for="from12" class="form-label"><i class="fas fa-birthday-cake"></i> เดือนเกิด</label>
                        <select required name="from12" class="form-select" aria-label="Default select example">
                            <option selected disabled value="">เลือกเดือนเกิด</option>
                            <option value="มกราคม">มกราคม</option>
                            <option value="กุมภาพันธ์">กุมภาพันธ์</option>
                            <option value="มีนาคม">มีนาคม</option>
                            <option value="เมษายน">เมษายน</option>
                            <option value="พฤษภาคม">พฤษภาคม</option>
                            <option value="มิถุนายน">มิถุนายน</option>
                            <option value="กรกฎาคม">กรกฎาคม</option>
                            <option value="สิงหาคม">สิงหาคม</option>
                            <option value="กันยายน">กันยายน</option>
                            <option value="ตุลาคม">ตุลาคม</option>
                            <option value="พฤศจิกายน">พฤศจิกายน</option>
                            <option value="ธันวาคม">ธันวาคม</option>
                        </select>
                    </div>
                    <div class="col">
                        <label for="from13" class="form-label"><i class="fas fa-birthday-cake"></i> ปีเกิด (พ.ศ.)</label>
                        <input type="text" class="form-control" placeholder="ปีที่เกิด" required name="from13" />
                    </div>
                </div>
                <!-- แถวที่7 -->
                <div class="row g-3 mt-0">
                    <div class="col">
                        <label for="from14" class="form-label"><i class="far fa-map"></i> บ้านเลขที่</label>
                        <input type="text" class="form-control" placeholder="ที่อยู่ปัจจุบัน" required name="from14" />
                    </div>
                    <div class="col">
                        <label for="from15" class="form-label"><i class="far fa-map"></i> ตรอก/ซอย</label>
                        <input type="text" class="form-control" placeholder="ไม่มีให้ใส่ -" required name="from15" />
                    </div>
                    <div class="col">
                        <label for="from16" class="form-label"><i class="far fa-map"></i> ถนน/หมู่ที่</label>
                        <input type="text" class="form-control" placeholder="หมู่ที่" required name="from16" />
                    </div>
                </div>
                <!-- แถวที่8 -->
                <div class="row g-3 mt-0">
                    <div class="col">
                        <label for="from17" class="form-label"><i class="far fa-map"></i> แขวง/ตำบล</label>
                        <input type="text" class="form-control" placeholder="ตำบล" required name="from17" />
                    </div>
                    <div class="col">
                        <label for="from18" class="form-label"><i class="far fa-map"></i> เขต/อำเภอ</label>
                        <input type="text" class="form-control" placeholder="อำเภอ" required name="from18" />
                    </div>
                </div>
                <!-- แถวที่9 -->
                <div class="row g-3 mt-0">
                    <div class="col">
                        <label for="from19" class="form-label"><i class="far fa-map"></i> จังหวัด</label>
                        <input type="text" class="form-control" placeholder="จังหวัด" required name="from19" />
                    </div>
                    <div class="col">
                        <label for="from20" class="form-label"><i class="far fa-envelope"></i> รหัสไปรษณีย์</label>
                        <input type="text" class="form-control" placeholder="รหัสไปรษณีย์" required name="from20" />
                    </div>
                </div>
                <!-- แถวที่10 -->
                <div class="row g-3 mt-0">
                    <div class="col">
                        <label for="from21" class="form-label"><i class="fas fa-mobile-alt"></i> เบอร์โทร</label>
                        <input type="text" class="form-control" placeholder="เบอร์โทร" required name="from21" />
                    </div>
                </div>
                <!-- แถวที่11 -->
                <div class="row g-3 mt-0">
                    <div class="col">
                        <label for="from22" class="form-label"><i class="far fa-user"></i> ชื่อบิดา</label>
                        <input type="text" class="form-control" placeholder="เช่น นายก้าวหน้า ดีเด่น" required name="from22" />
                    </div>
                </div>
                <!-- แถวที่12 -->
                <div class="row g-3 mt-0">
                    <div class="col">
                        <label for="from23" class="form-label"><i class="far fa-user"></i> ชื่อมารดา</label>
                        <input type="text" class="form-control" placeholder="เช่น นางดีเลิศ ดีเด่น" required name="from23" />
                    </div>
                </div>
                <!-- แถวที่14 -->
                <div class="row g-3 mt-0">
                    <div class="col">
                        <label for="from24" class="form-label"><i class="far fa-user"></i> ชื่อผู้ปกครอง</label>
                        <input type="text" class="form-control" placeholder="เช่น นางดีเลิศ ดีเด่น" required name="from24" />
                    </div>
                </div>
                <!-- แถวที่16 -->
                <div class="row g-3 mt-0">
                    <div class="col">
                        <label for="from25" class="form-label"><i class="far fa-user"></i> ชื่อ-นามสกุล นายทะเบียนอวท.</label>
                        <select required name="from25" class="form-select" aria-label="Default select example">
                            <option selected disabled value="">เลือกชื่อนายทะเบียน</option>
                            <option value="นางสาวสรัลธร เด็ดดวงรัมย์">นางสาวสรัลธร เด็ดดวงรัมย์</option>
                        </select>
                    </div>
                </div>
                <!-- แถวที่17 -->
                <div class="row g-3 mt-0">
                    <div class="col">
                        <label for="from26" class="form-label">
                            <i class="fas fa-envelope-open-text"></i> อีเมล <br />
                            อีเมลที่ใช้งานได้ต้องเป็นอีเมลที่ไม่มีจุดตรงอีเมล<br />
                            <i class="fas fa-check"></i> Thanakon014@gmail.com<br />
                            <i class="fas fa-times"></i> Thana.kon014@gmail.com
                        </label>
                        <input type="text" class="form-control" placeholder="ป้อนอีเมลเพื่อตอบกลับ" required name="from26" />
                    </div>
                </div>
                <br />
                <div class="mb-3">
                    <button type="submit" class="btn btn-primary"><i class="fas fa-save"></i> บันทึกข้อมูล</button>
                </div>
            </form>
        </div>
        <script>
            function save(data) {
                event.preventDefault();
                google.script.run.withSuccessHandler(success).record(data);
            }
            function success() {
                document.getElementById("search-form").reset();
                Swal.fire({
                    position: "center",
                    icon: "success",
                    title: "บันทึกข้อมูลของคุณสำเร็จแล้ว",
                    showConfirmButton: false,
                    timer: 1500,
                });
            }
        </script>
        <script src="//cdn.jsdelivr.net/npm/sweetalert2@11"></script>
        <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/js/bootstrap.bundle.min.js" integrity="sha384-ka7Sk0Gln4gmtz2MlQnikT1wXgYsOg+OMhuP+IlRH9sENBO0LRn5q+8nbTov4+1p" crossorigin="anonymous"></script>
    </body>
</html>

