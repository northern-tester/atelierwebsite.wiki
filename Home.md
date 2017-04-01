Welcome to the atelierwebsite wiki! It contains various bits and bats around developing this site:

### Deployment

This is currently running on a Digi Ocean instance

* Ask me for login details
* Pull the latest from here
* npm install for new modules
* npm start

### Nav Header Mixin

* Mixin added for nav header
* Takes an array of page names which can then be matched to a route.
* - var navitems = ["Sponsor Us","Previous Ateliers"]; - "Sponsor Us" is matched to "/sponsors" and rendered.
* This doesn't handle no items or items that don't exist, it will just show nothing.
