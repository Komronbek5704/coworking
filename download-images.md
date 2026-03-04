# Rasmlarni Yuklash Uchun Ko'rsatmalar

## Muammo
Hozirgi vaqtda rasmlar ko'rinmayotgan sababi - biz faqat placeholder fayllarini yaratdik, haqiqiy rasm fayllari emas.

## Yechim Variantlari

### Variant 1: Rasmlarni Avtomatik Yuklash
Quyidagi skriptni ishga tushiring:

```bash
# Skript faylini yaratish
cat > download-images.sh << 'EOF'
#!/bin/bash

# Rasmlar papkasini yaratish
mkdir -p media/images/zones
mkdir -p media/images/hero

# Rasmlarni yuklash
echo "Rasmlar yuklanmoqda..."

# Hero rasm
wget -O "media/images/hero/workspace-hero.jpg" \
  "https://images.unsplash.com/photo-1611224923853-80b023f02d71?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80"

# Zona rasmlari
wget -O "media/images/zones/zone-open-workspace.jpg" \
  "https://images.unsplash.com/photo-1497366216548-37526070297c?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80"

wget -O "media/images/zones/zone-vr-meeting.jpg" \
  "https://images.unsplash.com/photo-1611224923853-80b023f02d71?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80"

wget -O "media/images/zones/zone-private-office.jpg" \
  "https://images.unsplash.com/photo-1586023492125-27b2c045efd7?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80"

wget -O "media/images/zones/zone-creative-studio.jpg" \
  "https://images.unsplash.com/photo-1521737604893-d14cc237f11d?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80"

wget -O "media/images/zones/zone-tech-lab.jpg" \
  "https://images.unsplash.com/photo-1563013544-824ae1b704d3?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80"

wget -O "media/images/zones/zone-focus-pods.jpg" \
  "https://images.unsplash.com/photo-1587825140708-dfaf72ae4b04?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80"

echo "Barcha rasmlar muvaffaqiyatli yuklandi!"
EOF

# Skriptni ishga tushirish
chmod +x download-images.sh
./download-images.sh
```

### Variant 2: Qo'lb Yuklash (Windows)
Har bir rasmni alohida yuklang:

1. **Hero rasm**:
   - URL: https://images.unsplash.com/photo-1611224923853-80b023f02d71?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80
   - Saqlash: `media/images/hero/workspace-hero.jpg`

2. **Zona rasmlari** (har birini alohida yuklang):
   - Open Workspace: https://images.unsplash.com/photo-1497366216548-37526070297c?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80
   - VR Meeting: https://images.unsplash.com/photo-1611224923853-80b023f02d71?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80
   - Private Office: https://images.unsplash.com/photo-1586023492125-27b2c045efd7?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80
   - Creative Studio: https://images.unsplash.com/photo-1521737604893-d14cc237f11d?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80
   - Tech Lab: https://images.unsplash.com/photo-1563013544-824ae1b704d3?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80
   - Focus Pods: https://images.unsplash.com/photo-1587825140708-dfaf72ae4b04?ixlib=rb-4.0.3&auto=format&fit=crop&w=400&q=80

### Variant 3: Vaqtincha Yechim (Fallback)
Agar rasmlarni hozir yuklab bo'lmasangiz, veb-saytni tashqi URL lar bilan ishlating:

```html
<!-- HTML faylida URL larni qaytarish -->
<img src="https://images.unsplash.com/photo-1611224923853-80b023f02d71?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" 
     alt="Futuristic tech coworking space" class="rounded-lg shadow-2xl neon-glow">
```

## Tekshirish
Rasmlar to'g'ri yuklanganini tekshirish uchun:
1. Brauzerda F12 oching
2. Console ga o'ting
3. Rasmlarning yo'llarini tekshiring (404 xatolik bo'lmasligi kerak)

## Qo'shimcha
- Agar sizda `wget` bo'lmasa, `curl` yoki brauzer orqali yuklang
- Rasmlar hajmi 500KB dan oshmasligi maqbul
- WebP format afzalroq (kichikroq hajm uchun)
