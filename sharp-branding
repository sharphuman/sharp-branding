import streamlit as st
import numpy as np
import cv2
from PIL import Image
import io

# ==============================================================================
# 💎 SHARP BRAND STUDIO
# ==============================================================================
# 1. INPUT: Any image (JPG/PNG) with a black background.
# 2. PROCESS: Uses OpenCV to convert Black pixels -> Transparent Alpha.
# 3. OUTPUT: High-Quality PNG.
# ==============================================================================

st.set_page_config(page_title="Brand Studio", page_icon="💎", layout="wide")

st.markdown("""
<style>
    .stApp { background-color: #0e1117; color: #e0e0e0; }
    h1 { color: #00e5ff !important; font-family: monospace; }
    .transparency-check {
        background-image: linear-gradient(45deg, #333 25%, transparent 25%), 
                          linear-gradient(-45deg, #333 25%, transparent 25%), 
                          linear-gradient(45deg, transparent 75%, #333 75%), 
                          linear-gradient(-45deg, transparent 75%, #333 75%);
        background-size: 20px 20px;
        padding: 20px;
        border-radius: 8px;
    }
</style>
""", unsafe_allow_html=True)

def remove_black_background(image_input):
    # 1. Decode the image
    file_bytes = np.asarray(bytearray(image_input.read()), dtype=np.uint8)
    img = cv2.imdecode(file_bytes, cv2.IMREAD_COLOR)
    
    # 2. Convert to Grayscale to get brightness data
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
    
    # 3. Create the Alpha (Transparency) Channel
    # Logic: If a pixel is black (0), Alpha is 0 (Invisible). 
    # If it's bright (255), Alpha is 255 (Opaque).
    # We add a small boost (10) so dim neon lines don't vanish.
    _, alpha = cv2.threshold(gray, 10, 255, cv2.THRESH_BINARY)
    
    # Optional: Soften the edges for a smoother look
    # alpha = cv2.GaussianBlur(alpha, (3,3), 0)

    # 4. Split the color channels
    b, g, r = cv2.split(img)
    
    # 5. Merge them back together with the new Alpha channel
    rgba = [b, g, r, alpha]
    dst = cv2.merge(rgba, 4)
    
    return dst

st.title("💎 Sharp Brand Studio")
st.caption("Asset Refiner // Black-to-Transparent Converter")

col1, col2 = st.columns(2)

with col1:
    st.markdown("### 1. Upload Asset")
    uploaded_file = st.file_uploader("Drop your JPG/PNG here", type=['jpg', 'jpeg', 'png'])

if uploaded_file:
    # Process the image
    processed_img = remove_black_background(uploaded_file)
    
    # Convert OpenCV format (BGRA) to PIL format (RGBA) for Streamlit
    processed_pil = Image.fromarray(cv2.cvtColor(processed_img, cv2.COLOR_BGRA2RGBA))
    
    with col2:
        st.markdown("### 2. Result (Transparent)")
        # Display on checkerboard to prove transparency
        st.markdown('<div class="transparency-check">', unsafe_allow_html=True)
        st.image(processed_pil, use_container_width=True)
        st.markdown('</div>', unsafe_allow_html=True)
        
        # Prepare Download
        buf = io.BytesIO()
        processed_pil.save(buf, format="PNG")
        byte_im = buf.getvalue()
        
        st.download_button(
            label="⬇️ Download True PNG",
            data=byte_im,
            file_name="sharp_asset_transparent.png",
            mime="image/png",
            type="primary"
        )
