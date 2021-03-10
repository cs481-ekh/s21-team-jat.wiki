## Building
Ensure Node.js and PIP are installed and up to date. Clone the repository:
```
git clone https://github.com/cs481-ekh/s21-team-jat.git
```

To build for production:
```
npm run build-prod
```

To build for development:
```
npm run build
```

If you're using Windows, you may need to build manually:
```
npm install

# if pandas is not installed
pip install pandas
```

## Running
Run with verbose logging and automatic server reloading on changes:
```
npm run dev
```

Run as production:
```
npm start
```

## Testing
To test the application, build for development and then run:
```
npm test
```

If you're using Windows, you may need to test manually:
```
# Mocha tests and coverage
npx run nyc mocha

# Python tests
python3 python/test_read_data_unittest.py
```