## API Notes

API Keys take time

HeRe ArE mY aPi KeYS:
GOOGLE: fahdjsktEYU47UI2738l-fhkhHSGDHJG8ugdhiu-GHghdjka
DARKSKY: fJHKFuyytEYUIYEIUEI848U2178E-HEJGHIOAGIO90E9FS1337H4X

## SuperAgent Notes

#### BASIC REQUESTS

request
   .get('/search')
   .then(res => {
      // res.body, res.headers, res.status
   })
   .catch(err => {
      // err.message, err.response
   });

#### HTTP METHOD

request
   .get('https://example.com/search')
   .then(res => {

   });

#### HEADER FIELDS

request
   .get('/search')
   .set({ 'API-Key': 'foobar', Accept: 'application/json' })
   .then(callback);

#### RETRY

request
   .get('https://example.com/search')
   .retry(2) // or:
   .retry(2, callback)
   .then(finished);
   .catch(failed);