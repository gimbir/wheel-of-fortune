# Wheel of Fortune - Raffle Application

A simple and elegant spin the wheel raffle application. Add names, spin the wheel, and randomly
select a winner!

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

## Features

- **Add Names**: Add names individually or in bulk
- **Weight System**: Set a chance multiplier (1-10) for each name
- **Duplicate Names Support**: Add the same name multiple times (displayed in the same color)
- **Bulk Add**: Add multiple names separated by commas or line breaks
- **Sound Effects**: Tick sound while spinning, celebration melody when winner is announced
- **Animations**:
  - Smooth wheel spinning
  - Pointer wobble effect (on each segment pass)
  - Confetti rain (when winner is announced)
- **Responsive Design**: Adapts to different screen sizes

## Usage

1. Open `index.html` in your browser
2. Enter a name and click "Ekle" (Add) button (or press Enter)
3. Optionally adjust the weight value (higher = more chance)
4. After adding at least 2 names, click "ÇEVİR!" (SPIN!) button
5. Watch the wheel spin and see the winner!

### Bulk Add Names

1. Click "+ Toplu İsim Ekle" (+ Bulk Add Names) button
2. Enter names separated by commas or one name per line:
   ```
   Alice, Bob, Charlie
   ```
   or
   ```
   Alice
   Bob
   Charlie
   ```
3. Click "Hepsini Ekle" (Add All) button

### Weight System

The weight value determines a name's chance of winning:

- Weight 1: Normal chance
- Weight 2: 2x chance
- Weight 10: 10x chance

Example: If Alice (weight: 3) and Bob (weight: 1) are added, Alice has 75% chance and Bob has 25%
chance of winning.

## Technologies

- **HTML5 Canvas**: Wheel rendering
- **CSS3**: Animations and styling
- **JavaScript (Vanilla)**: Application logic
- **Web Audio API**: Sound effects (no external files required)

## File Structure

```
carkifelek/
├── index.html     # Complete application in a single file (HTML + CSS + JS)
├── README.md      # Documentation (Turkish)
└── README.en.md   # Documentation (English)
```

## Browser Support

Works in all modern browsers:

- Chrome
- Firefox
- Safari
- Edge

## License

This project is free to use.
