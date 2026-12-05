import tkinter as tk

# =================================
# NIGERIAN MULTILINGUAL DICTIONARY
# =================================

dictionary = {
    "Hello": {
        "Hausa": "Sannu",
        "Igbo": "Ndewo",
        "Yoruba": "Báwo",
        "Nupe": "Ke o wona o",
        "Tiv": "M sugh u",
    },
    "Good morning": {
        "Hausa": "Ina kwana",
        "Igbo": "Ụtụtụ ọma",
        "Yoruba": "Ẹ káàárọ̀",
        "Nupe": "Kube lazhin",
        "Tiv": "U nder dedoo",
    },
    "Thank you": {
        "Hausa": "Na gode",
        "Igbo": "Daalụ",
        "Yoruba": "Ẹ ṣé",
        "Nupe": "Kube tun",
        "Tiv": "M ngu sughun",
    },
    "Yes": {
        "Hausa": "Eh",
        "Igbo": "Ee",
        "Yoruba": "Bẹ́ẹ̀ ni",
        "Nupe": "Eh",
        "Tiv": "Een",
    },
    "No": {
        "Hausa": "A'a",
        "Igbo": "Mba",
        "Yoruba": "Bẹ́ẹ̀ kọ́",
        "Nupe": "A'a",
        "Tiv": "Ei",
    },
    "Water": {
        "Hausa": "Ruwa",
        "Igbo": "Mmiri",
        "Yoruba": "Omi",
        "Nupe": "Nuwan",
        "Tiv": "Mngerem",
    },
    "Food": {
        "Hausa": "Abinci",
        "Igbo": "Nri",
        "Yoruba": "Oúnjẹ",
        "Nupe": "Yigboro",
        "Tiv": "Kwaghyan",
    },
    "House": {
        "Hausa": "Gida",
        "Igbo": "Ụlọ",
        "Yoruba": "Ilé",
        "Nupe": "Emi",
        "Tiv": "Ya",
    },
    "Book": {
        "Hausa": "Littafi",
        "Igbo": "Akwụkwọ",
        "Yoruba": "Ìwé",
        "Nupe": "Litafi",
        "Tiv": "Takerada",
    },
    "School": {
        "Hausa": "Makaranta",
        "Igbo": "Ụlọ akwụkwọ",
        "Yoruba": "Ilé-ẹ̀kọ́",
        "Nupe": "Makaranta",
        "Tiv": "Makeranta",
    },
    "Child": {
        "Hausa": "Yaro",
        "Igbo": "Nwa",
        "Yoruba": "Ọmọ",
        "Nupe": "Zhìna",
        "Tiv": "Wanye",
    },
    "Mother": {
        "Hausa": "Uwa",
        "Igbo": "Nne",
        "Yoruba": "Ìyá",
        "Nupe": "Nna",
        "Tiv": "Ngô",
    },
    "Father": {
        "Hausa": "Uba",
        "Igbo": "Nna",
        "Yoruba": "Bàbá",
        "Nupe": "Nda",
        "Tiv": "Ter",
    },
    "Sun": {
        "Hausa": "Rana",
        "Igbo": "Anyanwụ",
        "Yoruba": "Oòrùn",
        "Nupe": "Eyin",
        "Tiv": "Iyange",
    },
    "Moon": {
        "Hausa": "Wata",
        "Igbo": "Ọnwa",
        "Yoruba": "Òṣùpá",
        "Nupe": "Etswa",
        "Tiv": "Uwer",
    },
    "Fire": {
        "Hausa": "Wuta",
        "Igbo": "Ọkụ",
        "Yoruba": "Iná",
        "Nupe": "Ena",
        "Tiv": "Usu",
    },
    "Tree": {
        "Hausa": "Itace",
        "Igbo": "Osisi",
        "Yoruba": "Igi",
        "Nupe": "Chigbe",
        "Tiv": "Kon",
    },
    "Road": {
        "Hausa": "Hanya",
        "Igbo": "Ụzọ",
        "Yoruba": "Ọ̀nà",
        "Nupe": "Eba",
        "Tiv": "Gbenda",
    },
    "Come": {
        "Hausa": "Zo",
        "Igbo": "Bịa",
        "Yoruba": "Wá",
        "Nupe": "Ya",
        "Tiv": "Va",
    },
    "Go": {
        "Hausa": "Tafi",
        "Igbo": "Gaa",
        "Yoruba": "Lọ",
        "Nupe": "Lo",
        "Tiv": "Za",
    },
}

# =================================
# SEARCH & CLEAR FUNCTIONS
# =================================


def search_word(event=None):
    query = search_entry.get().strip().casefold()
    results_box.config(state="normal")
    results_box.delete("1.0", tk.END)

    if not query:
        results_box.insert(tk.END, "Type a word to begin searching.")
        results_box.config(state="disabled")
        return

    found = False

    for english, translations in dictionary.items():
        if query in english.casefold():
            found = True
            results_box.insert(tk.END, f"\n{english.upper()}\n")
            results_box.insert(tk.END, "=" * 35 + "\n")
            for language, translation in translations.items():
                results_box.insert(tk.END, f"\n{language}: {translation}")
            results_box.insert(tk.END, "\n")
        else:
            for language, translation in translations.items():
                if query in translation.casefold():
                    found = True
                    results_box.insert(tk.END, f"\n{translation} ({language})\n")
                    results_box.insert(tk.END, f"English: {english}\n")
                    results_box.insert(tk.END, "-" * 35 + "\n")

    if not found:
        results_box.insert(tk.END, "\nWord not found.\n\nTry another word.")

    results_box.config(state="disabled")


def clear_search():
    search_entry.delete(0, tk.END)
    results_box.config(state="normal")
    results_box.delete("1.0", tk.END)
    results_box.insert(tk.END, "Type a word to begin searching.")
    results_box.config(state="disabled")
    search_entry.focus_set()


# =================================
# MAIN WINDOW
# =================================

root = tk.Tk()
root.title("Nigerian Dictionary")
root.geometry("650x650")
root.minsize(400, 500)
root.configure(bg="#101827")

# =================================
# TITLE
# =================================

title = tk.Label(
    root,
    text="NIGERIAN DICTIONARY",
    font=("Arial", 24, "bold"),
    fg="#38BDF8",
    bg="#101827",
)
title.pack(pady=(25, 5))

subtitle = tk.Label(
    root,
    text="Five Languages. One Dictionary.",
    font=("Arial", 11),
    fg="white",
    bg="#101827",
)
subtitle.pack(pady=5)

# =================================
# SEARCH BAR
# =================================

search_frame = tk.Frame(
    root,
    bg="#1E293B",
    padx=10,
    pady=10,
)
search_frame.pack(
    fill="x",
    padx=25,
    pady=20,
)

search_entry = tk.Entry(
    search_frame,
    font=("Arial", 16),
    bg="#F8FAFC",
    fg="#111827",
    relief="flat",
)
search_entry.pack(
    side="left",
    fill="x",
    expand=True,
    ipady=10,
)
search_entry.bind("<KeyRelease>", search_word)
search_entry.focus_set()

clear_button = tk.Button(
    search_frame,
    text="Clear",
    command=clear_search,
    bg="#EF4444",
    fg="white",
    font=("Arial", 10, "bold"),
    relief="flat",
)
clear_button.pack(side="right", padx=(8, 0), ipady=8)

# =================================
# RESULTS AREA
# =================================

result_title = tk.Label(
    root,
    text="SEARCH RESULTS",
    font=("Arial", 13, "bold"),
    fg="#38BDF8",
    bg="#101827",
)
result_title.pack(pady=5)

results_box = tk.Text(
    root,
    font=("Arial", 13),
    bg="#1E293B",
    fg="white",
    relief="flat",
    wrap="word",
    padx=15,
    pady=15,
)
results_box.pack(
    fill="both",
    expand=True,
    padx=25,
    pady=10,
)
results_box.insert(tk.END, "Type a word to begin searching.")
results_box.config(state="disabled")

root.mainloop()
