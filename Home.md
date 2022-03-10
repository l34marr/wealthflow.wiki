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