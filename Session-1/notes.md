# Code with html 
    <div id="root">
        <h1>Session 1</h1>
    </div>

# Code with javascript
    
    <div id="root"></div>

    <script>
        const heading = document.createElement('h1');
        heading.innerHTML = 'Session 1';
        document.getElementById('root').appendChild(heading);
    </script>

# Code using react 
    <script crossorigin src="https://unpkg.com/react@18/umd/react.development.js"></script>
    <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>

    <div id="root"></div>
    <script>
        const heading = React.createElement('h1', {}, 'Hello World');
        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(heading);
    </script>

# Code using some complex structure
