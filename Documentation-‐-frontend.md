# 1. Some UI components use ShadCN.

ShadCN documentation: https://ui.shadcn.com/

ShadCN installation: https://ui.shadcn.com/docs/installation/next

We used the style `new-york` and css variables.
All the shadcn settings are in `components.json` file.

### Why shadcn?
Ease of use and high degree of customizability.

### Particularities related to ShadCn

#### Dropown launching a modal

https://stackoverflow.com/questions/77185827/shadcn-dialog-inside-of-dropdown-closes-automatically

#### Drowdown inside a modal



# 2. Icons are from `react-icons` [library](https://react-icons.github.io/react-icons/icons/tb/).

React-icons documentation: https://react-icons.github.io/react-icons/

In particular, we're using the Tabler icons subset.

## Why?
### Why `react-icons`?
The icons are neat and modern and the library is easy to use.
### Why `Tabler` subset?
Because the very first icon we needed was the one for gender, and the Tabler subset has the nicest looking ones. Also they pair well with our chosen font.

# 3. Styles
We are using Tailwind.css, so using Tailwind classes is preferred.
If there is anything that requires more custom styles, we are using SASS for that.

## SASS for custom styles
Go to `src/styles`, create a `_[page_name].scss` file, write your styles there, then import it into `main.scss`.