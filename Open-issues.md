# Custom breakpoints in Material-UI do not work for `theme.breakpoints.down()`

Material-UI's original breakpoints are changed and an additional breakpoint `xxl` is added as follows:
```
declare module '@material-ui/core/styles/createBreakpoints' {
  interface BreakpointOverrides {
    xxl: true;
  }
}

const theme = createMuiTheme({
  breakpoints: {
    values: {
      xs: 0,
      sm: 426,
      md: 769,
      lg: 1025,
      xl: 1441,
      xxl: 1921,
    },
  },
});
```

## Normal Behavior
Because 769 <= md < 1025, the following code
```
[theme.breakpoints.down('md')]: {
    backgroundColor: 'red',
},
``` 
produces this media query
```
@media (max-width: 1024.95px)
.makeStyles-button-2 {
    background-color: red;
}
```

## Issue
Because 1441 <= xl < 1921, changing the parameter to `xl`
```
[theme.breakpoints.down('xl')]: {
    backgroundColor: 'red',
},
``` 
should produce
```
@media (max-width: 1920.95px)
.makeStyles-button-2 {
    background-color: red;
}
```
but instead, we get
```
@media (min-width: 0px)
.makeStyles-button-5 {
    background-color: red;
}
```

`theme.breakpoints.down('xl')` is supposed to apply to screen sizes < 1921, but instead it applies to screen sizes < infinity. It seems like the `xxl` breakpoint at 1921 isn't registered as an upper limit because `xxl` is a custom breakpoint.