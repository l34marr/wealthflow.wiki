[node-sass is deprecated, use sass instead](https://stackoverflow.com/questions/70281346/node-js-sass-version-7-0-0-is-incompatible-with-4-0-0-5-0-0-6-0-0)

```
function padLeadingZeros(num, size) {
    var s = num+"";
    while (s.length < size) s = "0" + s;
    return s;
}
```

[react-bootstrap Button Width](https://stackoverflow.com/questions/63327930/resizing-the-button-of-reactbootstrap-in-reactjs)


```
// https://www.youtube.com/watch?v=xsobTiTNMl8
// https://www.pluralsight.com/guides/how-to-capture-the-value-of-dropdown-lists-with-react-bootstrap
import React from 'react'
import { Dropdown, DropdownButton } from 'react-bootstrap';
import 'bootstrap/dist/css/bootstrap.min.css';

class ArrayList extends React.Component
{   
  myFlow = {
    myArray: ["SetBack", "Ordinary", "Victory"]
  }
    
  render() {
    return(
      <div>
        <select>
        {this.myFlow.myArray.map(data=>(
          <option>{data}</option>
        ))}         
        </select>
        <DropdownButton id="dropdown-basic-button" title="Select Current Flow">
          {this.myFlow.myArray.map(data=>(
        <Dropdown.Item title={data}>{data}</Dropdown.Item>
        ))}
        </DropdownButton>
      </div>
    );
  }
}

export default ArrayList;
```
[Passing onClick](https://www.robinwieruch.de/react-css-styling/)
```
import React from 'react';

function App() {
  const [fruits, setFruits] = React.useState([
    { id: '1', name: 'Apple', isFavorite: false },
    { id: '2', name: 'Peach', isFavorite: true },
    { id: '3', name: 'Strawberry', isFavorite: false },
  ]);

  function handleClick(item) {
    const newFruits = fruits.map((fruit) => {
      if (fruit.id === item.id) {
        return {
          id: fruit.id,
          name: fruit.name,
          isFavorite: !fruit.isFavorite,
        };
      } else {
        return fruit;
      }
    });

    setFruits(newFruits);
  }

  return (
    <div>
      <h3>with no styling</h3>

      <Basket items={fruits} onClick={handleClick} />
    </div>
  );
}

function Basket({ items, onClick }) {
  return (
    <ul>
      {items.map((item) => (
        <li key={item.id}>
          {item.name}
          <button type="button" onClick={() => onClick(item)}>
            {item.isFavorite ? 'Unlike' : 'Like'}
          </button>
        </li>
      ))}
    </ul>
  );
}

export default App;
```
[React Router v6 | Public and Protected Routes](https://www.youtube.com/watch?v=rGmJYIUwxdo)

useOutletContext in react-router-dom [keeps context passed](https://youtu.be/4jIP__1DWyc) along the components