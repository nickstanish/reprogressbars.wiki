# Setup actions

Note: this is the [Ducks](https://github.com/erikras/ducks-modular-redux) style where actions and reducers are in the same file

```javascript
const BEGIN_LOADING = "BEGIN_LOADING";
const END_LOADING = "END_LOADING";


export function beginLoading(){
  return {
    type: ApplicationActions.BEGIN_LOADING
  };
}

export function endLoading(){
  return {
    type: ApplicationActions.END_LOADING
  };
}


const initialState = {
  loadingCount: 0
};

export default function reducer(state = initialState, action) {
  switch(action.type) {
    case BEGIN_LOADING:
      return {
        ...state,
        loadingCount: state.loadingCount + 1
      };
    case END_LOADING:
      return {
        ...state,
        loadingCount: state.loadingCount - 1
      };
    default:
      return state;
  }
}
```

# Call actions when loading

```javascript
dispatch(beginLoading());
fetch(url, options)
  .catch(error => {
    handleError(error);
  })
  .then(() => {
    dispatch(endLoading());
  });
```

# Display indicator

```javascript
@connect((state, props) => {
  return {
    isLoading: state.loading.loadingCount > 0
  };
})
export default class Application extends Component {
  render() {
    return (
      <div>
        <ProgressBar isLoading={this.props.isLoading} />
        {this.props.children}
      </div>
    );
  }
}
```
