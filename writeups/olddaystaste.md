# Old Days Taste 🍋 - Writeup

- **Category:** OSINT
- **Author:** BinaryTwins (Kabilan, Hohin)
- **Flag:** `L3M0N{Safari_Restaurant_11.927311793829173_75.35307277533728}`

---

## 1. Challenge Overview
Players are provided with a story describing college memories at an academy where the author and their gang studied, spent time improving skills, and hung out at a restaurant located directly below the academy. The author recalls an old photograph showing a building near their academy that stands opposite a landmark temple.

Along with the story, players receive a single image: `image.jpeg`.

The flag format is specified as:
`L3M0N{Name_Restaurant_latitude_longitude}`

---

## 2. Image Analysis & Orientation
Upon opening `image.jpeg`:
1. The photograph is a Street View-style snapshot pointing upward toward a multi-story salmon/pink building with decorative balcony railings.
2. Observing the watermark text faintly printed on the building's facade / balcony ("© 2026 Google") reveals that the text is mirrored (written backwards).
3. The signboard visible on the lower-left beneath the blue corrugated roof is also flipped horizontally.

To make the text legible, flip the image horizontally (mirror horizontally).

---

## 3. Geolocation & Landmark Search
1. In the flipped image, examine the details:
   - Mirrored text becomes legible.
   - The area represents Kannur, Kerala (Puthiyatheru / Chirakkal region).
2. The prompt mentions three key spatial relationships:
   - A training academy / skill center where students study.
   - An old building near the academy opposite a local temple.
   - A restaurant situated directly below or adjacent to the academy where students hung out.
3. Identifying the landmark temple opposite the building in Puthiyatheru, Kannur leads directly to the location of **Safari Restaurant** on the main road / highway in Puthiyatheru, Valapattanam / Chirakkal, Kannur, Kerala.

---

## 4. Flag Formulation
- Restaurant Name: `Safari_Restaurant`
- Latitude: `11.927311793829173`
- Longitude: `75.35307277533728`

Constructing the flag according to the format:
`L3M0N{Safari_Restaurant_11.9273_75.3530}`
