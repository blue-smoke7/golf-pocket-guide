GOLF POCKET GUIDE — MVP

Files:
- index.html: responsive mobile-first app with all 12 approved shot cards
- manifest.webmanifest: installable PWA metadata
- sw.js: service worker for offline caching after first successful load

To test locally, serve this folder from localhost (service workers require localhost or HTTPS).
To use on iPhone, publish the folder to an HTTPS static host, open the URL in Safari, then use Share > Add to Home Screen. Open once while online so the app files can be cached.

This is a first functional content/navigation build. It does not yet include custom photography/illustrations, favorites, cloud sync, or user editing.
