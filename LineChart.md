### LineChart

Ik heb ervoor gekozen om een linechart te gaan maken. Ik wil op met een dropdown menu landen tonen waaruit gekozen kan worden. Na het kiezen van het land wil ik de line visualiseren hoe de prijs van de bigmac zich heeft veranderd kwa prijs in de afgelopen jaren.
Voor het maken van de linechart heb ik deze tutorial gebruikt. [Line Chart by observablehq.com](https://observablehq.com/@d3/line-chart)

Om een chart te tonen in react heb ik alle code eerst gestopt in een UseEffect, deze hook is er voor zodat mijn chart geactiveerd wordt telkens als er data en country geüpdatet wordt.

```js
 useEffect(() => {
    //set width, height and margins
    const margin = { top: 30, right: 20, bottom: 30, left: 50 };
    const width = 1150 - margin.left - margin.right;
    const height = 500 - margin.top - margin.bottom;
    const dateFormat = d3.timeParse('%Y-%m-%d');

    // Delete current charts
    d3.select(chartRef.current).selectAll('*').remove();

    // append svg to the chart div and translate it
    const svg = d3
      .select(chartRef.current)
      .append('svg')
      .attr('width', width + margin.left + margin.right)
      .attr('height', height + margin.top + margin.bottom)
      .append('g')
      .attr('transform', `translate(${margin.left}, ${margin.top})`);

    //function to define the x scale and map data to width of svg
    const x = d3
      .scaleTime()
      .domain(d3.extent(data, (d) => dateFormat(d.date)))
      .range([0, width])
      .nice();

    // append x axis to svg
    svg
      .append('g')
      .attr('transform', `translate(0, ${height})`)
      .call(d3.axisBottom(x).tickPadding(5))
      .call((g) => g.select('.domain').attr('stroke', '#777777'))
      .selectAll('.tick line')
      .attr('stroke', '#777777')
      .call((g) =>
        g.selectAll('text').attr('color', '#555555').attr('font-size', '12px')
      );

    //function to define the y scale and map data to height of svg
    const y = d3
      .scaleLinear()
      .domain(
        d3.extent(
          data.filter((d) => d.name === selectedCountry),
          (d) => +d.dollar_price
        )
      )
      .range([height, 0])
      .nice();

    // append y axis to svg
    svg
      .append('g')
      .call(d3.axisLeft(y))
      .call((g) => g.select('.domain').remove())
      .call((g) => g.selectAll('text').attr('color', '#555555'))
      .selectAll('.tick line')
      .attr('stroke', '#777777')
      .call((g) =>
        g
          .select('.tick:last-of-type text')
          .clone()
          .attr('x', 3)
          .attr('y', -20)
          .attr('text-anchor', 'start')
          .attr('font-weight', 'bold')
          .attr('color', '#999999')
          .text('Dollar Price')
      );

    svg
      .append('path')
      .datum(data.filter((d) => d.name === selectedCountry))
      .transition()
      .duration(800)
      .attr('fill', 'none')
      .attr('stroke', 'steelblue')
      .attr('stroke-width', 1.5)
      .attr(
        'd',
        d3
          .line()
          .curve(d3.curveMonotoneX)
          .x((d) => x(dateFormat(d.date)))
          .y((d) => y(+d.dollar_price))
      );
  }, [data, selectedCountry]);
``` 

De data die ik fetch sla ik tijdelijk op door middel van een usestate(). Ook het gekozen land die ik uitkies in de dropdown menu. Met een useState hook kan je data opslaan in een variabel om het renderen te laten werken in react. Als de data wordt verandert met gebruik van een usestate zal deze hoek een trigger geven om de component te re-renderen.
```js
 const [data, setData] = useState([]);
 const [selectedCountry, setSelectedCountry] = useState('Argentina');
```

Mijn dropdown menu laat ik mappen door de landen namen die beschikbaar zijn in mijn dataset.
```js
<select
        name='country'
        id='country'
        value={selectedCountry}
        onChange={handleCountryChange}
      >
        <option value=''>Select Country</option>
        {[...new Set(data.map((d) => d.name))].map((d) => (
          <option key={d} value={d}>
            {d}
          </option>
        ))}
      </select>
```