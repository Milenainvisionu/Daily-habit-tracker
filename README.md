import pypdfium2 as pdfium
import os

pdf_path = "Milena Gukengeimer (1).pdf"
pdf = pdfium.PdfDocument(pdf_path)
print("Total pages:", len(pdf))

os.makedirs("extracted_images", exist_ok=True)
img_counter = 0

for page_idx in range(len(pdf)):
    page = pdf[page_idx]
    # Render full page as reference image
    bitmap = page.render(scale=1.5)
    pil_image = bitmap.to_pil()
    page_img_path = f"extracted_images/page_{page_idx+1}.png"
    pil_image.save(page_img_path)
    print(f"Saved {page_img_path} ({pil_image.size})")
