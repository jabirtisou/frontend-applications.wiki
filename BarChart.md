

### Barchart maken
Op dag 2 was ik begonnen om eerst een barchart te gaan maken met een hard coded dataset. Dit heb ik gemaakt aan de hand van deze [tutorial](https://codepen.io/sgratzl/pen/PooYYzb). Ik ben dit echter in react gaan maken omdat suwi het aanbeveelde. Zelf vind ik react super chill om te gebruiken. Ik heb vaker kleine dingen gemaakt in react zoals clone apps. Dus ik heb wel al wat redelijke kennis kunnen maken.

```js

  const margin = {top: 40, bottom: 10, left: 120, right: 20};
  const width = 800 - margin.left - margin.right;
  const height = 600 - margin.top - margin.bottom;

  // Creates sources <svg> element
  const svg = d3.select('body').append('svg')
              .attr('width', width+margin.left+margin.right)
              .attr('height', height+margin.top+margin.bottom);

  // Group used to enforce margin
  const g = svg.append('g')
              .attr('transform', `translate(${margin.left},${margin.top})`);

  // Global variable for all data
  const data = [66.38, 21.51, 23.37, 34.17, 36.21];

  const bar_height = 50;

  /////////////////////////
  // TODO create a nested title element that shows the value as tooltip

  // Render the chart with new data

  // DATA JOIN
  const rect = g.selectAll('rect').data(data).join(
    // ENTER 
    // new elements
    (enter) => enter.append('rect').attr('x', 0),
    // UPDATE
    // update existing elements
    (update) => update,
    // EXIT
    // elements that aren't associated with data
    (exit) => exit.remove()
    );

  // ENTER + UPDATE
  // both old and new elements
  rect
    .attr('height', bar_height)
    .attr('width', (d) => d * 7)
    .attr('y', (d, i) => i*(bar_height+5));
```

### Dataset inladen

Na het maken van barchart wilde ik mijn eigen data van de big Mac in gaan laden. Eerst heb ik kleine wijzigingen gedaan in mijn fetch bestand omdat het eerst een code was die ik in node gebruikte met node-fetch. Ik heb mijn code verandert in async en await. Ook gebruik ik try en catch voor error handling. Ik geef het ook een export zodat ik in app.js getData kan importeren.

https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Async_await

```js
//import fetch from "node-fetch"; // Importing node-fetch
 // fetch("https://api.jsonbin.io/b/617fc7b54a82881d6c688213")
  //   .then(function (response) {
  //     // The JSON data will arrive here
  //     return response.json();
  //   })
  //   .then(function (data) {
  //     // Functions will be executed here
  //     let latestDatas = parseOnlyLatestDate(data);
  //     let latestDatasWithDecimal = parseDecimals(latestDatas);
  //     //console.log(latestDatasWithDecimal);
  //     return latestDatasWithDecimal
  //   })
  //   .catch(function (err) {
  //     // If an error occured, it will be catched here
  //     console.log(err);
  //   });
};;

export const getData = async () => {
  try {
    const data = await fetch(
      "https://api.jsonbin.io/b/618fca350ddbee6f8b0aaac3"
    ).then((res) => res.json());

    let latestDatas = parseOnlyLatestDate(data);
    let latestDatasWithDecimal = parseDecimals(latestDatas);
    return latestDatasWithDecimal
    
  } catch (error) {
    console.log(error)
  }
```

### Data toevoegen in chart

Om mijn data in te laden in app.js. Importeer ik hem bovenaan in app.js

```js
import { getData } from "./fetch";
```


### UseEffect
Nu kan ik getdata toewijzen aan een variabel genaamd data in een aseffect()
In App.js wordt de functie fetchData() geactiveerd in een useEffect() om dit vervolgens in een usestate op te gaan slaan.
```js
useEffect(() => {
    const fetchData = async (selectedYear) => {
      const data = await getData(+selectedYear);
      setBarData(data);
    };


    fetchData(year);
  }, [year]);
```

### UseState
Met een useState hook kan je data opslaan in een variabel om het renderen te laten werken in react. Als de data wordt verandert met gebruik van een usestate zal deze hoek een trigger geven om de component te re-renderen. 
```js
  const [barData, setBarData] = useState(null);
```

Omdat ik mijn gefechte data in de variabel data heb staan kan ik deze nu gaan gebruiken in mijn d3 code. In de y ass wil ik de namen van de landen hebben. Aller eerst stop ik dat in de .domain om het aantal landen aan te kaarten. In de x ass wil ik de dollar prijzen hebben staan hier geef ik een max aan zodat het tot de hoogste dollar prijs gaat. Om de landen te tonen en de dollar prijzen gebruik ik axis. 

```js
const y = d3
        .scaleBand()
        .domain(data.map((d) => d.name))
        .range([0, height])
        .padding(0.4);

      svg.append("g").call(d3.axisLeft(y));

      const x = d3
        .scaleLinear()
        .domain([0, d3.max(data, (d) => d.dollar_price)])
        .range([0, width])
        .nice();
      svg
        .append("g")
        .attr("transform", `translate(0, ${height})`)
        .call(d3.axisBottom(x));

      const rects = svg
        .selectAll("rect")
        .data(data)
        .enter()
        .append("rect")
        .attr("x", 0)
        .attr("y", (d) => y(d.name));

      rects
        .transition()
        .duration(1000)
        .attr("x", (d) => x(0))
        .attr("y", (d) => y(d.name))
        .attr("width", (d) => x(d.dollar_price))
        .attr("height", y.bandwidth())
        .attr("fill", "#f7f7f7")
        .attr("stroke", "#fff")
        .attr("stroke-width", "0.5px");
```

Na het inladen van mijn data ben ik erachter gekomen dat er dubbele values in mijn dataset stonden. Hierdoor moest ik mijn fetch bestand gaan aanpassen.

https://stackoverflow.com/questions/15125920/how-to-get-distinct-values-from-an-array-of-objects-in-javascript

```js
    const uniqueCountries = [
      ...new Map(countryByYear.map((item) => [item.name, item])).values(),
    ];

    return uniqueCountries;
```
