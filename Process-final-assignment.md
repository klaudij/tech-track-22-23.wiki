## Fetching the data
After deciding what i wanted as for my subject, i started with fetching the [data](https://raw.githubusercontent.com/washingtonpost/data-game-of-thrones-deaths/master/game-of-thrones-deaths-data.csv) i found. This didn't go as easy as i thought...  ༼ಢ_ಢ༽

The data that i found is a csv string. I started looking into how i could download a csv string in the form of a url into a csv file, i sadly didn't get wiser.. After i started looking into how i could convert the csv string into JSON with javascript. Didn't found much that could help me, however what i did found was a [codepen where you can convert your csv string into JSON](https://codepen.io/theprojectsomething/pen/OwppWW) and vice versa. 

- csv string converter ---> https://codepen.io/theprojectsomething/pen/OwppWW

So i used this method to convert the csv string into a JSON file. With help of this converter i also downloaded the csv file.
Next i exported the csv.file into google sheets. 

Thanks to the code below i found the [hosted API for getting your google sheets as JSON](https://github.com/benborgers/opensheet#readme) :
`	
	fetch('https://opensheet.elk.sh/1tO9SS1f9RQZ0Ay0BmkczJVkCxWcAhzGtcSDpzheKTZI/responses')
		.then(res => res.json())
		.then(data => {
					`