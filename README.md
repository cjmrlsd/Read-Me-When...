from reportlab.lib.pagesizes import landscape
from reportlab.pdfgen import canvas
from reportlab.lib.units import cm
from reportlab.lib import colors
from reportlab.lib.utils import ImageReader
import os

# --- CONFIGURATION ---
FILENAME = "Read_Me_When_Book.pdf"
PAGE_WIDTH = 18 * cm
PAGE_HEIGHT = 17 * cm
AUTHOR_PHOTO = "621154604_900763216256467_3817954918342105062_n (1).jpg" # Update this if you renamed the file

# --- COLORS ---
COLOR_BEIGE = colors.HexColor("#F5F5DC")      # Aged Paper
COLOR_COFFEE = colors.HexColor("#4B3621")     # Dark Brown Text/Ink
COLOR_ARMY = colors.HexColor("#4B5320")       # Borders/Structure
COLOR_PINK = colors.HexColor("#FFD1DC")       # Pastel Pink (Accents)
COLOR_CREAM = colors.HexColor("#FFFDD0")      # Label Background

# --- FONTS ---
# Standard PDF fonts are safe to use anywhere
FONT_TYPEWRITER = "Courier"
FONT_TYPEWRITER_BOLD = "Courier-Bold"
FONT_HANDWRITING = "Times-Italic" # Simulates handwriting in standard PDF fonts
FONT_HANDWRITING_BOLD = "Times-BoldItalic"

def draw_background(c):
    """Fills the page with a vintage beige color."""
    c.setFillColor(COLOR_BEIGE)
    c.rect(0, 0, PAGE_WIDTH, PAGE_HEIGHT, fill=1, stroke=0)

def draw_label(c, text, x, y, font=FONT_TYPEWRITER, size=12, bg_color=COLOR_CREAM, text_color=colors.black):
    """Draws a typewriter-style label/stamp."""
    c.setFont(font, size)
    width = c.stringWidth(text, font, size) + 10
    height = size + 8
    
    # Draw label background (sticker look)
    c.setFillColor(bg_color)
    c.setStrokeColor(colors.black)
    c.rect(x - 5, y - 5, width, height, fill=1, stroke=1)
    
    # Draw text
    c.setFillColor(text_color)
    c.drawString(x, y + 2, text)

def draw_wrapped_text(c, text, x, y, width, font=FONT_HANDWRITING, size=12, color=COLOR_COFFEE, line_spacing=18):
    """Draws text that wraps automatically."""
    c.setFont(font, size)
    c.setFillColor(color)
    
    words = text.split(' ')
    line = ""
    current_y = y
    
    for word in words:
        # Check for special [PINK] tag
        if "[PINK INK]:" in word or "[PINK" in word:
             # This is a basic implementation, complex rich text requires Platypus
             # For this script, we will strip the tag and change color for the whole block if detected
             # or just ignore the tag for the flow, but let's try to handle it simply
             pass

        test_line = line + word + " "
        if c.stringWidth(test_line, font, size) < width:
            line = test_line
        else:
            c.drawString(x, current_y, line)
            current_y -= line_spacing
            line = word + " "
    c.drawString(x, current_y, line)
    return current_y # Return new Y position

def create_book():
    c = canvas.Canvas(FILENAME, pagesize=(PAGE_WIDTH, PAGE_HEIGHT))
    c.setTitle("Read Me When...")
    c.setAuthor("Your Name")

    # ==========================================
    # PART 1: FRONT MATTER
    # ==========================================

    # Sheet 1: Half-Title
    draw_background(c)
    draw_label(c, "READ ME WHEN...", PAGE_WIDTH/2 - 40, PAGE_HEIGHT/2)
    c.showPage()

    # Sheet 2: Title Page
    draw_background(c)
    draw_label(c, "READ ME WHEN...", PAGE_WIDTH/2 - 40, PAGE_HEIGHT - 4*cm)
    draw_wrapped_text(c, "A Survival Guide for the Distance Between Manila and Sweden.", 2*cm, PAGE_HEIGHT-6*cm, 14*cm, font=FONT_TYPEWRITER, size=10, color=colors.black)
    
    # Graphic: Map
    c.setStrokeColor(COLOR_ARMY)
    c.setDash(3, 3)
    c.line(3*cm, 8*cm, 15*cm, 8*cm) # Line
    c.setDash(1, 0)
    c.circle(3*cm, 8*cm, 0.2*cm, fill=1, stroke=0) # MNL
    c.drawString(2.5*cm, 7.3*cm, "MNL")
    c.circle(15*cm, 8*cm, 0.2*cm, fill=1, stroke=0) # SWE
    c.drawString(14.5*cm, 7.3*cm, "SWE")
    # Tiny plane
    c.drawString(9*cm, 8.2*cm, "✈")

    c.setFont(FONT_TYPEWRITER, 10)
    c.drawCentredString(PAGE_WIDTH/2, 3*cm, "By [Your Name]")
    c.drawCentredString(PAGE_WIDTH/2, 2*cm, "The Hermit Heart Press")
    c.showPage()

    # Sheet 3: Copyright
    draw_background(c)
    c.setFont(FONT_TYPEWRITER, 8)
    c.setFillColor(colors.black)
    text = """Copyright © 2026 by [Your Name]
All rights reserved. No part of this publication may be reproduced... 
except in your heart.
ISBN: 12-20-2025 (Official Date)
Printed in: Quezon City, Metro Manila
First Edition: February 2026
Warning: Contains excessive amounts of cheese, R&B references, and longing."""
    t = c.beginText(1*cm, 4*cm)
    t.setFont(FONT_TYPEWRITER, 8)
    t.textLines(text)
    c.drawText(t)
    c.showPage()

    # Sheet 4: Dedication
    draw_background(c)
    c.setFont(FONT_HANDWRITING, 14)
    c.setFillColor(COLOR_PINK)
    c.drawCentredString(PAGE_WIDTH/2, PAGE_HEIGHT/2 + 20, "To Lexi,")
    c.drawCentredString(PAGE_WIDTH/2, PAGE_HEIGHT/2, "For stopping the hermit mode.")
    c.drawCentredString(PAGE_WIDTH/2, PAGE_HEIGHT/2 - 20, "For being the unexpected plot twist.")
    c.showPage()

    # Sheet 5: Table of Contents 1
    draw_background(c)
    draw_label(c, "C O N T E N T S", 1*cm, PAGE_HEIGHT - 2*cm)
    toc_text = """FRONT MATTER
Dedication ..................................... iii
Foreword: The Rules ............................ v

PART I: THE CONTEXT
Prologue: The Hermit & The Unexpected ...... 09
Chapter I: The Distance .................... 10
The Math (Time Zones) ....................... 11
The Grind (4PM - 1AM) ....................... 12
The Medium (Screens) ........................ 13
The Why (Loving You) ........................ 14

PART II: THE LETTERS
Chapter II: Open When... ................... 15
When You Miss Me ............................ 16
When You Are Overwhelmed .................... 17
When We Have a Misunderstanding ............. 18
When You Feel Lonely in Sweden .............. 19
When You Are Sick ........................... 20
When You Want to Hear About My Day .......... 21
When You Need a Confidence Boost ............ 22
When You Crave Filipino Food ................ 23
When You Crave Swedish Candy ................ 24
When You Need a Laugh ....................... 25"""
    t = c.beginText(1*cm, PAGE_HEIGHT - 4*cm)
    t.setFont(FONT_TYPEWRITER, 9)
    t.setLeading(12)
    t.textLines(toc_text)
    c.drawText(t)
    c.showPage()

    # Sheet 6: Table of Contents 2
    draw_background(c)
    draw_label(c, "C O N T E N T S (Cont.)", 1*cm, PAGE_HEIGHT - 2*cm)
    toc_text_2 = """When It Is Our Monthsary .................... 26
When You Feel "Ugly" ........................ 27
When You Are Jealous ........................ 28
When You Can't Sleep ........................ 29
When You Doubt Yourself ..................... 30
Short Letters & Notes (Collection) ........ 31-69
The Final Letter (The Plane Ride) ........... 70

PART III: THE PROMISE
Chapter III: July 2026 ..................... 71
Epilogue: Thailand ...................... 72
The Vow ..................................... 78

BACK MATTER
Acknowledgments ................................ 80
Appendix A: Artifacts of Us ................ 81
Glossary of Terms .............................. 84
Bibliography ................................... 85
Emotional Index ................................ 86
About the Author ............................... 89
Colophon ....................................... 90"""
    t = c.beginText(1*cm, PAGE_HEIGHT - 4*cm)
    t.setFont(FONT_TYPEWRITER, 9)
    t.setLeading(12)
    t.textLines(toc_text_2)
    c.drawText(t)
    c.showPage()

    # Sheets 7-8: Foreword
    for i in range(2):
        draw_background(c)
        if i == 0:
            draw_label(c, "FOREWORD", 1*cm, PAGE_HEIGHT - 2*cm)
            draw_wrapped_text(c, "\"This book was handcrafted for a specific purpose: to bridge the gap between us. It is 18x17cm of paper, but it holds 5,900 miles of intent.", 1*cm, PAGE_HEIGHT - 4*cm, 16*cm)
            draw_wrapped_text(c, "The Rules of Reading:", 1*cm, PAGE_HEIGHT - 7*cm, 16*cm, font=FONT_TYPEWRITER_BOLD)
            draw_wrapped_text(c, "1. Do not read the 'Body Matter' all at once.", 1*cm, PAGE_HEIGHT - 8*cm, 16*cm)
            draw_wrapped_text(c, "2. Consult the Table of Contents or Index when you feel a specific emotion.", 1*cm, PAGE_HEIGHT - 9.5*cm, 16*cm)
            draw_wrapped_text(c, "3. Treat this book as a proxy for me. If you need me, open it.\"", 1*cm, PAGE_HEIGHT - 12*cm, 16*cm)
        c.showPage()

    # ==========================================
    # PART 2: BODY MATTER
    # ==========================================

    # Sheet 9: Prologue
    draw_background(c)
    draw_label(c, "PROLOGUE: The Hermit", 1*cm, PAGE_HEIGHT - 2*cm)
    prologue = """Once upon a time, there was a 26-year-old in Manila who was ready to close the door. I was preparing for 'hermit mode.' I had my games, I had my routine, I had my walls up.
    
But the universe loves a plot twist. You didn't knock; you just appeared. And suddenly, December 20, 2025, wasn't just a date on a calendar—it was the start of a new timeline."""
    
    # Manual color handling for the "Pink" part
    c.setFont(FONT_HANDWRITING, 12)
    c.setFillColor(COLOR_COFFEE)
    c.drawString(1*cm, PAGE_HEIGHT - 4*cm, "Once upon a time, there was a 26-year-old in Manila...")
    c.drawString(1*cm, PAGE_HEIGHT - 5*cm, "I was preparing for 'hermit mode.'")
    c.setFillColor(COLOR_PINK)
    c.drawString(1*cm, PAGE_HEIGHT - 7*cm, "But the universe loves a plot twist.")
    c.drawString(1*cm, PAGE_HEIGHT - 8*cm, "You didn't knock; you just appeared.")
    c.showPage()

    # Sheet 10: Divider
    c.setFillColor(COLOR_ARMY)
    c.rect(0, 0, PAGE_WIDTH, PAGE_HEIGHT, fill=1, stroke=0)
    draw_label(c, "CHAPTER I: THE CONTEXT", PAGE_WIDTH/2 - 3*cm, PAGE_HEIGHT/2)
    c.showPage()

    # Sheets 11-14: The Context
    # Sheet 11
    draw_background(c)
    draw_wrapped_text(c, "We live in different hours, but the same moment.", 2*cm, 15*cm, 14*cm)
    c.circle(5*cm, 10*cm, 1.5*cm, stroke=1, fill=0) # Clock 1
    c.circle(12*cm, 10*cm, 1.5*cm, stroke=1, fill=0) # Clock 2
    c.drawString(4*cm, 8*cm, "Manila (4PM)")
    c.drawString(11*cm, 8*cm, "Sweden (Wait..)")
    c.showPage()

    # Sheet 12
    draw_background(c)
    draw_wrapped_text(c, "My 4 PM to 1 AM shift is for us. Every debt I pay is a step closer to the plane ticket.", 2*cm, 14*cm, 14*cm)
    c.showPage()

    # Sheet 13
    draw_background(c)
    draw_wrapped_text(c, "Screens are cold, but they are our window. I promise to keep the glass clean.", 2*cm, 14*cm, 14*cm)
    c.rect(7*cm, 6*cm, 4*cm, 6*cm) # Phone shape
    c.showPage()

    # Sheet 14
    draw_background(c)
    draw_wrapped_text(c, "Why do we do this? Because easy is boring.", 2*cm, 14*cm, 14*cm)
    c.setFillColor(COLOR_PINK)
    c.setFont(FONT_HANDWRITING_BOLD, 14)
    c.drawCentredString(PAGE_WIDTH/2, 10*cm, "Because loving you is an adventure.")
    c.showPage()

    # Sheet 15: Divider
    c.setFillColor(COLOR_PINK)
    c.rect(0, 0, PAGE_WIDTH, PAGE_HEIGHT, fill=1, stroke=0)
    draw_label(c, "CHAPTER II: OPEN WHEN...", PAGE_WIDTH/2 - 3*cm, PAGE_HEIGHT/2, bg_color=COLOR_COFFEE, text_color=colors.white)
    c.showPage()

    # Sheets 16-30: Specific Letters
    letters = [
        "Open When... You miss me.\n\nLook at the moon. It's the same one I see in QC. I am holding your hand in spirit right now.",
        "Open When... You are overwhelmed.\n\nStop. Breathe. Inhale (1, 2, 3). Exhale. You don't have to carry the world today. Just carry yourself. I've got the rest.",
        "Open When... We have a misunderstanding.\n\nRead this before you reply. [PINK]: I love you. We are on the same team. This is just a glitch in the server.",
        "Open When... You feel lonely in Sweden.\n\nI know it gets cold there. I know I'm far. But remember the plans we have. Remember Thailand. July is coming.",
        "Open When... You are sick.\n\nI’d give anything to bring you soup. Drink a full glass of water for me. Right now.",
        "Open When... You want to hear about my day.\n\nToday was... (Describe your routine: work, guitar, cycling). Whatever I did, I thought of you.",
        "Open When... You need a confidence boost.\n\n[PINK]: You are the main character. Never forget that.",
        "Open When... You are craving Filipino food.\n\n[Drawing of Adobo placeholder]. I owe you a food tour in Manila one day.",
        "Open When... You are craving Swedish candy.\n\nGo get some! You deserve a treat. Put it on my tab (I'll pay you back in kisses).",
        "Open When... You need a laugh.\n\n[Place meme here about 5'2 height].",
        "Open When... It's our Monthsary.\n\nAnother month down. Check the calendar. We are winning.",
        "Open When... You feel 'ugly'.\n\nI have the photos to prove otherwise. Don't make me spam the chat with screenshots.",
        "Open When... You are jealous.\n\nThere is no one else. My eyes are fixed on Sweden. My heart is locked.",
        "Open When... You can't sleep.\n\nClose your eyes. Imagine we are in Thailand. It's July. The air is warm. I'm right there.",
        "Open When... You doubt yourself.\n\nYou are the person who captured a guarded heart. That takes power. You are capable of anything."
    ]

    for content in letters:
        draw_background(c)
        lines = content.split('\n\n')
        header = lines[0]
        body = lines[1] if len(lines) > 1 else ""
        
        draw_label(c, header, 1*cm, PAGE_HEIGHT - 2*cm)
        if "[PINK]" in body:
            c.setFillColor(COLOR_PINK)
        else:
            c.setFillColor(COLOR_COFFEE)
        draw_wrapped_text(c, body.replace("[PINK]: ", ""), 1*cm, PAGE_HEIGHT - 5*cm, 16*cm)
        c.showPage()

    # Sheets 31-69: Short Prompts
    prompts = [
        "Open When... You need a hug.", "Open When... You are bored. (Send selfie)", 
        "Open When... You want to rage quit.", "Open When... It's raining outside.",
        "Open When... You want music. (R&B List)", "Open When... You miss my voice.",
        "Open When... You feel uninspired.", "Open When... You want to know a secret.",
        "Open When... You are happy!", "Open When... You accomplished something.",
        "Open When... You failed at something.", "Open When... We haven't talked in hours.",
        "Open When... You had a nightmare.", "Open When... You had a good dream.",
        "Open When... You want to see me silly.", "Open When... You want to see me serious.",
        "Open When... You miss your nephew.", "Open When... You want to play Roblox.",
        "Open When... You are overthinking.", "Open When... You want to give up on distance."
    ]
    
    # Fill remaining pages to reach 69
    while len(prompts) < (69 - 30):
        prompts.append("Open When... You miss me (Photo Version).")

    for prompt in prompts:
        draw_background(c)
        draw_label(c, prompt, 1*cm, PAGE_HEIGHT - 3*cm)
        # Add a placeholder box for doodle/sticker
        c.setStrokeColor(COLOR_ARMY)
        c.setDash(2, 2)
        c.rect(4*cm, 3*cm, 10*cm, 8*cm)
        c.drawCentredString(PAGE_WIDTH/2, 7*cm, "(Place Doodle/Sticker Here)")
        c.setDash(1, 0)
        c.showPage()

    # Sheet 70: Final Letter
    draw_background(c)
    draw_label(c, "Open When... We are on the plane to Thailand.", 1*cm, PAGE_HEIGHT - 2*cm)
    draw_wrapped_text(c, "Stop reading. Look at the person next to you (or waiting for you). It's happening.", 1*cm, 10*cm, 16*cm)
    c.showPage()

    # Sheet 71: Divider
    c.setFillColor(colors.gold)
    c.rect(0, 0, PAGE_WIDTH, PAGE_HEIGHT, fill=1, stroke=0)
    draw_label(c, "CHAPTER III: THE PROMISE", PAGE_WIDTH/2 - 3*cm, PAGE_HEIGHT/2)
    c.showPage()

    # Sheets 72-79: Epilogue
    epilogue_pages = [
        "EPILOGUE: July 2026",
        "This story doesn't end on the last page. It begins a new chapter in July 2026.",
        "The setting changes from 'Online' to 'Thailand.'",
        "The genre changes from 'Long Distance' to 'Romance.'",
        "And the characters finally meet.",
        "[Paste Photo of Thailand Here]",
        "My Vow: I will work hard, pay the debts, and get on that plane.",
        "[PINK]: See you soon, my love."
    ]
    for page_text in epilogue_pages:
        draw_background(c)
        if "[PINK]" in page_text:
            c.setFillColor(COLOR_PINK)
            c.setFont(FONT_HANDWRITING_BOLD, 16)
        else:
            c.setFillColor(COLOR_COFFEE)
            c.setFont(FONT_HANDWRITING, 14)
        c.drawCentredString(PAGE_WIDTH/2, PAGE_HEIGHT/2, page_text.replace("[PINK]: ", ""))
        c.showPage()

    # ==========================================
    # PART 3: BACK MATTER
    # ==========================================

    # Sheet 80: Acknowledgments
    draw_background(c)
    draw_label(c, "ACKNOWLEDGMENTS", 1*cm, PAGE_HEIGHT - 2*cm)
    ack_text = """The author would like to thank:
* The Internet: For keeping the signal strong.
* Roblox: For giving us a virtual space.
* R&B Music: For the mood.
* My Stepfather in LA: For stories to tell you.
* Lexi: For being the muse."""
    draw_wrapped_text(c, ack_text, 1*cm, PAGE_HEIGHT - 4*cm, 16*cm)
    c.showPage()

    # Sheets 81-88: Appendices (Simplified loops)
    extras = [
        "Exhibit A: The Song (Lyrics)",
        "Exhibit B: The Colors (Swatches)",
        "Exhibit C: The Chat Log",
        "GLOSSARY: Hermit Mode (Obsolete), Isekai (Metaphor)",
        "BIBLIOGRAPHY: Your Eyes, Our Late Night Talks",
        "EMOTIONAL INDEX: Anxiety (p17), Love (p16)",
        "EMOTIONAL INDEX (Cont.)",
        "EMOTIONAL INDEX (Cont.)"
    ]
    for extra in extras:
        draw_background(c)
        draw_label(c, extra, 1*cm, PAGE_HEIGHT - 2*cm)
        c.showPage()

    # Sheet 89: About the Author
    draw_background(c)
    draw_label(c, "ABOUT THE AUTHOR", 1*cm, PAGE_HEIGHT - 1.5*cm)
    
    # Try to load the image
    if os.path.exists(AUTHOR_PHOTO):
        try:
            # Draw image in a "Polaroid" style frame
            c.setFillColor(colors.white)
            c.rect(5*cm, 6*cm, 8*cm, 9*cm, fill=1, stroke=0) # White frame
            # Draw the image
            c.drawImage(AUTHOR_PHOTO, 5.5*cm, 7.5*cm, width=7*cm, height=7*cm, preserveAspectRatio=True, mask='auto')
        except Exception as e:
            print(f"Could not load image: {e}")
            c.drawString(6*cm, 10*cm, "[PHOTO PLACEHOLDER]")
    else:
        print(f"Image not found: {AUTHOR_PHOTO}")
        c.rect(5*cm, 7*cm, 8*cm, 8*cm)
        c.drawCentredString(PAGE_WIDTH/2, 11*cm, "Place Photo Here")

    bio_text = "\"[Your Name] is a 26-year-old creative based in the Philippines. Masculine-presenting, R&B enthusiast, and aspiring videographer. She enjoys photography, playing guitar, and cycling. She is currently taken by a girl in Sweden.\""
    draw_wrapped_text(c, bio_text, 2*cm, 5*cm, 14*cm, size=10)
    c.showPage()

    # Sheet 90: Colophon
    draw_background(c)
    c.setFont(FONT_TYPEWRITER, 8)
    c.drawCentredString(PAGE_WIDTH/2, PAGE_HEIGHT/2 + 10, "Typeset in Courier New and Handwriting.")
    c.drawCentredString(PAGE_WIDTH/2, PAGE_HEIGHT/2, "Printed on Recycled Paper.")
    c.drawCentredString(PAGE_WIDTH/2, PAGE_HEIGHT/2 - 10, "Made with Love.")
    c.setFont(FONT_TYPEWRITER_BOLD, 12)
    c.drawCentredString(PAGE_WIDTH/2, PAGE_HEIGHT/2 - 30, "END.")
    c.showPage()

    c.save()
    print(f"PDF generated successfully: {FILENAME}")

if __name__ == "__main__":
    create_book()
