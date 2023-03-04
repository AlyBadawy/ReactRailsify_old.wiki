The React component will need an entry point to be mounted on. 
To achieve that, we will create a controller named `ReactController`.

Start by running the following command: 
```
rails g controller react index
```

This will create the controller, first let's adjust the route to hit this controller by replacing the generated route in `routes.rb` file with the following:
```
Rails.application.routes.draw do
  root "react#index"
end
```

Also, replace the contents of `app/views/react/index.html.erb` with the following:
```
<div id="root" />
```
_Note:_ The above div will be replaced by React with the actual React application when rendered.

To create the boilerplate for the React Application, create a file named `app/javascript/application.ts` with the following contents:
```
// Entry point for the build script in your package.json
import '@hotwired/turbo-rails';
import './App/index.tsx';
```

and in `app\javascript\App\index.tsx` add the following:
```
import * as React from 'react';
import * as ReactDOM from 'react-dom/client';
import { App } from './App';

document.addEventListener('DOMContentLoaded', () => {
  const rootEl = document.getElementById('root');
  const root = ReactDOM.createRoot(rootEl!);
  root.render(
    <React.StrictMode>
      <App />
    </React.StrictMode>
  );
});
```

and in `app\javascript\App\App.tsx` add the following:
```
import * as React from 'react';

export const App = () => {
  return <div>Hello, world!</div>;
};
```

To test that everything is working as intended, add a file named `app\javascript\jest\App.test.tsx` with the following content:
```
import React from 'react';
import { render, screen } from '@testing-library/react';
import '@testing-library/jest-dom/extend-expect';
import { App } from '../App/App';

describe('App', () => {
  it('Renders the document with correct paragraph', () => {
    render(<App />);
    const paragraph = screen.getByText(/Hello, world!/i);
    expect(paragraph).toBeInTheDocument();
  });
});
```

and run the tests using:
```
yarn test
```