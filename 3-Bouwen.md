## FAQ
```html
		<details>
			<summary>
				Wat is frontend development?
			</summary>
			<p>Een frontend developer ontwerpt en bouwt websites in HTML, CSS en JavaScript. 
			Deze frontend talen leer je bij ons, je hebt dus geen voorkennis nodig.</p>
		</details>
		<details>
			<summary>
				Moet ik al kunnen coderen?
			</summary>
			<p>Nee, je hebt helemaal geen voorkennis nodig om te beginnen aan deze opleiding, 
			we kunnen je alles leren! Als je wel al voorkennis hebt, is dat alleen maar goed, 
			dan kunnen we je helpen je skills te verbeteren en te verdiepen in de stof.</p>
		</details>
		<details>
			<summary>
				Wat is een Associate Degree?
			</summary>
			<p>Nee, je hebt helemaal geen voorkennis nodig om te beginnen aan deze opleiding, 
			Een Associate degree-opleiding is een tweejarige hbo-opleiding op niveau 5. 
			Een Ad slaat een brug tussen het mbo-4 (niveau 4) en een hbo-bachelor (niveau 6). 
			Met een Associate degree kies je voor een praktijkgerichte hbo-opleiding; je wordt 
			opgeleid voor een beroep dat aansluit bij de praktijk. In dit geval word je opgeleid tot ‘
			frontend designer/developer' of kortweg ‘frontender’. Frontenders ontwerpen en maken interactieve,
			 toegankelijke toepassingen voor het web. Frontenders werken binnen het gebied van software development, 
			 interactieontwerp en digitaal visueel ontwerp.
			Na afronding van deze tweejarige hbo-opleiding, krijg je een wettelijk erkend hbo-diploma met de graad Associate 
			degree. Met dit Ad-diploma kun je direct aan de slag in het werkveld of doorstromen naar de bacheloropleiding 
			Communication and Multimedia Design (CMD).</p>
		</details>
```

## Switch
```html
		<h1>Switch control</h1>
		<input type="checkbox" id="html" name="fav_language" value="HTML">

```
### switch versie 2

In de 2de versie van deze switch heb ik een day/light switch gemaakt voor bijvoorbeeld een light/dark mode. Ik heb het via progressive enhancement opgebouwd, en daarna pleasurable gemaakt met css.

```css

&::before{
					transition: 0.35s ease-out;
					padding: 12.25px 7.41px;;
					content: "Aan";
					font-size: 1em;
					position: absolute;
					font-weight: 600;
					background: rgb(224,255,18);
					background: linear-gradient(183deg, rgba(224,255,18,1) 0%, rgba(232,213,72,1) 47%, rgba(241,218,76,1) 100%);
					margin-left: 5px;
					border-radius: 100%;
					border: 1px wavy black;
					margin-top: 5px;
					color: rgba(211, 211, 211, 0);
					box-shadow: 1px 1px 33px 0px rgba(251, 218, 67, 0.481);
					z-index: 3;
					
				}
				&:checked::before{
					padding: 12.25px 7.41px;;
					content: "Aan";
					font-size: 1em;
					position: absolute;
					font-weight: 600;
					background: rgb(176,176,176);
					background: linear-gradient(183deg, rgba(176,176,176,1) 0%, rgba(100,121,125,1) 47%, rgba(110,121,124,1) 100%);
					margin-left: 74px;
					border-radius: 100%;
					/* transition: ease-in 0.35s; */
					color: rgba(211, 211, 211, 0);
					box-shadow: -7px 1px 22px 0px rgba(209, 209, 209, 0.564);
					transition: ease-in 0.25s;
					
					
				}
```


## Carousel

```html
		<section> 
			<h1>Carrousel</h1>
			<ul class="carousel">
				<li class="carouselitem">“Websites leren bouwen, én praktijkervaring opdoen?” </li>
	
				<li class="carouselitem">“FDND is de enige HBO-opleiding voor Frontend Development in Nederland, in twee jaar stomen wij jou klaar voor het werkveld” </li>
	
				<li class="carouselitem">“Je werkt bij ons aan échte projecten voor échte opdrachtgevers”</li>
	
				<li class="carouselitem">“In het studiomodel werken studenten onder begeleiding van coaches en experts uit het vakgebied aan praktijkgerichte opdrachten”</li>
	
				<li class="carouselitem">“Bij FDND leer je websites bouwen en andere belangrijke skills die jij in de praktijk toe kan passen”</li>
	
				<li class="carouselitem">“Een Associate degree-opleiding is een tweejarige hbo-opleiding op niveau 5”</li>
			</ul>
			<button class="next"> previeus</button>
			<button class="previous"> next</button>
		</section>
		

		<details open>
			<summary>Demo video</summary>
			<video src="assets/carrousel.mp4" width="1298" height="469" controls muted autoplay loop>
				<a href="assets/carrousel.mp4">assets/carrousel.mp4</a>
			</video>
		</details>

```