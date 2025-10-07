# JFM Component Library

A modern React component library built with Storybook, providing reusable UI components for web applications.

## 🚀 Features

- **React Components**: Modern, accessible React components
- **Storybook**: Interactive component documentation and development
- **Testing**: Comprehensive testing with Vitest and Playwright
- **Accessibility**: Built-in accessibility features and testing
- **TypeScript Ready**: Full TypeScript support (when configured)

## 📦 Installation

```bash
npm install jfm-component-library
# or
yarn add jfm-component-library
# or
pnpm add jfm-component-library
```

## 🛠️ Development

### Prerequisites

- Node.js (version 16 or higher)
- npm, yarn, or pnpm

### Getting Started

1. Clone the repository:

```bash
git clone https://github.com/jamesfmcgrath/jfm-component-library.git
cd jfm-component-library
```

2. Install dependencies:

```bash
npm install
```

3. Start Storybook development server:

```bash
npm run storybook
```

This will start Storybook at `http://localhost:6006`

### Available Scripts

- `npm run storybook` - Start Storybook development server
- `npm run build-storybook` - Build Storybook for production
- `npm test` - Run tests

## 📚 Usage

### Basic Example

```jsx
import { Button } from 'jfm-component-library';

function App() {
  return (
    <Button variant="primary" size="medium">
      Click me!
    </Button>
  );
}
```

## 🧪 Testing

This library uses Vitest for unit testing and Playwright for browser testing.

```bash
npm test
```

## 📖 Documentation

Component documentation is available in Storybook. Run the development server to explore all available components, their props, and usage examples.

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines

- Follow the existing code style and patterns
- Add tests for new components
- Update Storybook stories for new components
- Ensure accessibility compliance
- Write clear commit messages

## 📄 License

This project is licensed under the ISC License.

## 👤 Author

**James McGrath**

- Website: [jamesfmcgrath.org](http://jamesfmcgrath.org/)
- Email: james@mcgrathmedia.com
- GitHub: [@jamesfmcgrath](https://github.com/jamesfmcgrath)

## 🙏 Acknowledgments

- Built with [Storybook](https://storybook.js.org/)
- Tested with [Vitest](https://vitest.dev/) and [Playwright](https://playwright.dev/)
- Accessibility testing with [Storybook a11y addon](https://storybook.js.org/addons/@storybook/addon-a11y)
