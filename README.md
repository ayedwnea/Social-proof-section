# Frontend Mentor - Social proof section solution

This is a solution to the [Social proof section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-proof-section-6e0qTv_bA). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview]
- [The challenge]
  Users should be able to:

- View the optimal layout depending on their device's screen size.
- See a responsive design on both desktop and mobile devices.

## Screenshot
  ![](desktop-design.png)![](phone-design.png) 
  
# [Links](#links)


## My process

### Built with
- Semantic HTML5
- CSS custom properties
- Flexbox
- CSS Grid
- Responsive Design
- Mobile-first principles


### What I learned
During this project I improved my understanding of combining CSS Grid and Flexbox.

I learned that Grid is useful for building the overall page layout, while Flexbox works well for aligning items inside components like the rating cards and testimonial cards.

I also became more comfortable using CSS custom properties to create a consistent spacing system and using the `clamp()` function to make typography responsive.

```css
.intro h1 {
    font-size: clamp(2.5rem, 5vw, 3.5rem);
}
```

```css
.hero{
    display:grid;
    grid-template-columns:1fr 1fr;
}
```


### Continued development
In future projects I would like to improve my responsive design skills by relying less on transforms for positioning and exploring more layout techniques with CSS Grid.
I also want to continue improving accessibility and writing cleaner, more reusable CSS.


### Useful resources
- Frontend Mentor - The project challenge.
- w3schools - Helped me understand CSS Grid and Flexbox.
- MDN- A useful reference for Flexbox and Grid layouts.

### AI Collaboration
I used ChatGPT during this project to review my HTML and CSS, identify areas for improvement, and learn more modern CSS practices.

The feedback helped me replace fixed widths with responsive sizing using `min()`, improve my use of Flexbox and Grid, and better organize my CSS. I still wrote the code myself while using AI as a learning and code review tool.

## Author
Email:ayaalqurashiQgmail.com
Frontend Mentor:https://www.frontendmentor.io/profile/ayedwnea






*********************************************************************************************************************

### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)







