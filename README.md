# about_me.js
```js
class AboutMe {
  name     = 'Kerem Kafaf';
  title    = 'Full Stack Developer';
  location = 'Turkey 🇹🇷';
  coach = 'The Odin Project';

  skills = [
    'JavaScript / TypeScript',
    'HTML / CSS',
    'React',
    'Googling',
  ];

  currently = {
    learning: 'Node.js',
    building: 'My own portfolio website',
  };

  social = {
    GitHub:   'https://github.com/keremkafaf',
    Email:  'kkeremkafaf@gmail.com',
  };

  sayHi() {
    console.log('Welcome to my profile! 👋');
  }
}

new AboutMe().sayHi();
```
