# Wedding Photo Creator - Vue.js + Tailwind CSS

Ứng dụng tạo ảnh cưới đẹp mắt sử dụng Vue.js 3 và Tailwind CSS.

## ✨ Tính Năng

- 📸 **Upload Ảnh**: Hỗ trợ drag & drop và click để chọn ảnh
- 🎨 **Chỉnh Sửa Ảnh**: Điều chỉnh độ sáng, tương phản, bão hòa
- 💕 **Phong Cách Ảnh**: Lãng mạn, Cổ điển, Hiện đại, Nghệ thuật
- 🏛️ **Chủ Đề Cưới**: Cổ điển, Sang trọng, Đồng quê, Biển, Vườn, Đô thị
- 🚀 **AI Processing**: Xử lý ảnh thông minh để tạo ảnh cưới đẹp
- 📱 **Responsive Design**: Tương thích mọi thiết bị
- 💾 **Download & Share**: Tải xuống và chia sẻ ảnh đã tạo

## 🛠️ Công Nghệ Sử Dụng

- **Vue.js 3** - Progressive JavaScript framework với Composition API
- **Tailwind CSS** - Utility-first CSS framework
- **TypeScript** - Static type checking
- **Vite** - Fast build tool
- **Pinia** - State management
- **Vue Router** - Client-side routing

## 🚀 Khởi Chạy Dự Án

### Yêu Cầu Hệ Thống
- Node.js 16+ 
- npm hoặc yarn

### Cài Đặt

1. Clone repository
```bash
git clone <your-repo-url>
cd Tool-Create-Image
```

2. Cài đặt dependencies
```bash
npm install
```

3. Khởi chạy development server
```bash
npm run dev
```

4. Build cho production
```bash
npm run build
```

## 📁 Cấu Trúc Dự Án

```
src/
├── assets/          # CSS và static assets
│   └── main.css    # Tailwind + custom styles
├── components/      # Vue components
├── App.vue         # Component chính với UI upload và editor
└── main.js         # Entry point
```

## 🎨 Custom Components

Dự án bao gồm các custom Tailwind components:

- `.btn-primary` - Nút chính với gradient pink-to-red
- `.btn-secondary` - Nút phụ
- `.card` - Card component với backdrop blur
- `.upload-area` - Vùng upload với hover effects
- `.slider` - Custom range slider
- `.style-button` - Nút chọn phong cách
- `.theme-button` - Nút chọn chủ đề

## 🔧 Scripts Có Sẵn

- `npm run dev` - Khởi chạy development server
- `npm run build` - Build cho production
- `npm run preview` - Preview production build
- `npm run lint` - Chạy ESLint
- `npm run format` - Format code với Prettier

## 📱 Giao Diện

Ứng dụng có giao diện hiện đại với:

- **Header**: Navigation bar với logo và help button
- **Upload Section**: Vùng drag & drop ảnh với visual feedback
- **Image Preview**: Xem trước ảnh đã upload với khả năng xóa
- **Editing Panel**: Các tùy chọn chỉnh sửa ảnh
- **Results**: Hiển thị ảnh đã được xử lý

## 🎯 Tính Năng Chính

### Upload Ảnh
- Hỗ trợ nhiều định dạng: JPG, PNG, GIF
- Giới hạn kích thước: 10MB mỗi ảnh
- Drag & drop hoặc click để chọn
- Preview ảnh real-time

### Chỉnh Sửa Ảnh
- **Phong cách**: 4 phong cách khác nhau
- **Màu sắc**: Điều chỉnh độ sáng, tương phản, bão hòa
- **Chủ đề**: 6 chủ đề cưới phổ biến

### Xử Lý Ảnh
- AI processing simulation
- Loading states với spinner
- Mock results với ảnh mẫu
- Download và share functionality

## 🔮 Phát Triển Tương Lai

- [ ] Tích hợp AI thực tế cho xử lý ảnh
- [ ] Thêm filters và effects
- [ ] Batch processing cho nhiều ảnh
- [ ] Social media integration
- [ ] User accounts và history
- [ ] Mobile app

## 📄 License

MIT

