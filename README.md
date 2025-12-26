Nama  : Adrian Ramadhan
NIM   : 231011402996
Kelas : 05TPLP005

Deskripsi: 
Program ini merupakan implementasi object detection menggunakan algoritma YOLO (You Only Look Once) 
versi YOLOv8 untuk mendeteksi wajah (face) dan masker (mask) pada gambar maupun video.

Dataset: 
sumber        : https://universe.roboflow.com/yolov8-dataset/face-mask-0zmpv
jumlah gambar : 848

Requirements:
- Python 3.9 – 3.11
Library yang Digunakan:
- ultralytics
- roboflo
- opencv-python
- matplotlib

Cara Menjalankan:
1. Install library yang dibutuhkan (pip install ultralytics roboflow opencv-python matplotlib)
2. Buka file "yolo_detect.ipynb" pada folder source_code
3. Pastikan file model tersedia
4. Siapkan gambar uji (test_5_pic & test_vid)
5. Jalankan seluruh cell notebook hingga proses deteksi selesai

Note!
- Dataset Face Mask tidak perlu diunduh secara langsung karena sudah disertakan nanti di program
- Pastikan untuk menyesuaikan path direktori pada kode program sesuai dengan lokasi folder di perangkat masing-masing
