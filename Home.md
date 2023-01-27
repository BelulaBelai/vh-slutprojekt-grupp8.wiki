Welcome to the vh-slutprojekt-grupp8 wiki!

# Credits:

This project is made by _Belula Belai_, _Camilla (Huyen) Nguyen_ & _Ali Hamze_

Contributors from other groups are: _Anton Peterson_, _Eleonora Anna Nocentini Sköldebrink_ , _Louise Kanizsai Ståhl_ & _Josefin Astborg_.

_Antons_ contribution:
```css
.me {
  background: white;
  opacity: 0.8;
  color: black;
  font-weight: bold;
  /* Antons contribution */
  animation: popup;
  animation-duration: 0.8s;
}

+@keyframes popup {
  0% {
    opacity: 0;
  }
  100% {
    opacity: 0.8;
  }
}
```


_Elonoras_ contribution: 

```html
 <div class="lds-hourglass"></div>
``` 

```css
.lds-hourglass {
  display: inline-block;
  position: relative;
  width: 80px;
  height: 80px;
}
.lds-hourglass:after {
  content: " ";
  display: block;
  border-radius: 50%;
  width: 0;
  height: 0;
  margin: 8px;
  box-sizing: border-box;
  border: 32px solid #fff;
  border-color: #fff transparent #fff transparent;
  animation: lds-hourglass 1.2s infinite;
}
@keyframes lds-hourglass {
  0% {
    transform: rotate(0);
    animation-timing-function: cubic-bezier(0.55, 0.055, 0.675, 0.19);
  }
  50% {
    transform: rotate(900deg);
    animation-timing-function: cubic-bezier(0.215, 0.61, 0.355, 1);
  }
  100% {
    transform: rotate(1800deg);
  }
}
``` 

_Louise_ contribution: 
```css 
h1 {
  width: 35vw;
  padding: 0.2em;
  text-align: center;
  margin: 20px auto;
  color: whitesmoke;
  /* Louise contribution */
  --borderWidth: 7px;
  background: #1d1f20;
  position: relative;
  border-radius: var(--borderWidth);
}

h1:after {
  content: "";
  position: absolute;
  top: calc(-1 * var(--borderWidth));
  left: calc(-1 * var(--borderWidth));
  height: calc(100% + var(--borderWidth) * 2);
  width: calc(100% + var(--borderWidth) * 2);
  background: linear-gradient(
    60deg,
    #f79533,
    #f37055,
    #ef4e7b,
    #a166ab,
    #5073b8,
    #1098ad,
    #07b39b,
    #6fba82
  );
  border-radius: calc(2 * var(--borderWidth));
  z-index: -1;
  animation: animatedgradient 3s ease alternate infinite;
  background-size: 300% 300%;
}

@keyframes animatedgradient {
  0% {
    background-position: 0% 50%;
  }
  50% {
    background-position: 100% 50%;
  }
  100% {
    background-position: 0% 50%;
  }
}
```
_Josefins_ contribution:
```html 
 <link
    rel="stylesheet"
    href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css"/>
 <h1 class="animate__animated animate__zoomInDown">ForkIt message app</h1>
```
