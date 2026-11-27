# Groupie Tracker

Groupie Tracker is a Go web app for exploring artists and their concert histories. Select an artist’s image in the catalog to see the members, formation year, first album date, and a table of concert dates grouped by location. The Go server fetches the data and renders both pages as HTML.

## Run locally

You need **Go 1.22.5 or later**, a free local port **8080**, and internet access to the [Groupie Trackers artists API](https://groupietrackers.herokuapp.com/api/artists). No API key or local database is required.

From the repository root:

```sh
cd groupie-tracker
go run .
```

Open [http://localhost:8080](http://localhost:8080) and select an artist. Start the server from the inner `groupie-tracker` directory so it can find its HTML templates. If the command prints the URL and immediately exits, check whether another service is already using port 8080.

## How the two pages get their data

| Page | What the server does |
| --- | --- |
| `GET /` | Fetches the artist list, decodes the JSON into Go structs, and renders a grid of images. Each image links to that artist’s ID. |
| `GET /artist?id=1` | Looks up the artist by ID and follows the API links for locations, dates, and their relationships. The detail page uses the relationship data to show which dates belong to each location. |

The dates and locations come from the API, not from a local schedule. The [fetch package](groupie-tracker/fetch/getata.go) combines the artist and the location-to-dates map for the [artist page template](groupie-tracker/tamplate/artist.html).