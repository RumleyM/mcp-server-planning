# Planning an MCP Server for WeatherFetch

**Course:** INFO-U762 Interoperability — Module 7, Assignment
**Student:** Matiwos Rumley

This plan builds on WeatherFetch, the weather app I designed in Module 4, Assignment 3, where a user typed a city name into a form, the app turned it into coordinates, fetched the forecast from Open-Meteo, and showed it on a dashboard. This assignment asks for the next step: first extend that RESTful API documentation to all four CRUD operations, then plan a Model Context Protocol (MCP) server in front of it, so an AI model can use the same data through tools instead of a person using a form. Almost everything in this course was new to me when I started, so I am writing this the way I understand it: in plain steps, with the terms explained as I go.

## Extending the WeatherFetch REST API to All Four CRUD Operations

CRUD is short for Create, Read, Update, and Delete — the four basic things an application can do with data. My Module 4 plan only had Read, because it only used GET requests. Here is the extended endpoint list for my WeatherFetch API layer, between the user (or later, the MCP server) and Open-Meteo. The GET endpoints come first; the favorites endpoints carry the writes:

| Endpoint | What it does |
|---|---|
| `GET /v1/search?name={city}&count=5` | Turns a city name into coordinates (Open-Meteo Geocoding API, `https://geocoding-api.open-meteo.com/v1/search`). |
| `GET /v1/forecast?latitude={lat}&longitude={lon}` | Current conditions, hourly forecast, and daily outlook in one combined call (`https://api.open-meteo.com/v1/forecast`). |
| `GET /api/favorites` | Lists the user's saved favorite cities. |

| Endpoint | What it does |
|---|---|
| `POST /api/favorites` | Saves a new favorite (name, latitude, longitude, preferred unit). **201 Created** with the favorite, or **400 Bad Request** if a field is missing or a coordinate is out of range. |
| `PUT /api/favorites/{id}` | Changes a saved favorite, like its display name or unit. Returns the updated favorite, or 404 for a missing id. |
| `DELETE /api/favorites/{id}` | Removes a saved favorite and returns a confirmation message. |

I want to be plain about one thing here. Open-Meteo itself is read-only — it only accepts GET, and nothing of mine is stored there to update or delete. So the writes live in the one part of the system that is mine: the favorites list, which my app stores itself. Read covers the weather and the favorites; Create, Update, and Delete cover the favorites, the only data my application owns.

## a. Underlying API Selection

The public API underneath all of this is **Open-Meteo** (https://open-meteo.com/), the same API I chose in Module 4. Its Geocoding API turns a city name into coordinates, and its Forecast API turns coordinates into weather — current conditions, hourly forecast, daily outlook — all as JSON. It is free and needs no API key, so my MCP server holds no secret key that could leak.

Open-Meteo is a good fit for exposure to an AI model for three reasons. First, the data is simple and structured — a temperature is a number, a condition is a code — so a model can work with it without guessing. Second, weather questions are exactly what people ask an AI assistant in plain language: "What is the weather in Spartanburg this weekend?" Third, the weather data is read-only and low-risk — the only changeable thing in my design is the user's own favorites list.

Two REST ideas hold this design up.

**Resource identification** means every piece of data has its own address, and the address names the thing, not an action. `/v1/search` names the city search, `/v1/forecast` names the forecast for one location, and `/api/favorites/{id}` names one saved favorite. Put simply, if I can point at it with one URL, it is a resource.

**Statelessness** means the API remembers nothing between requests. If I want Tokyo's forecast in Fahrenheit, the latitude, longitude, and unit all go in that request — the API does not remember my last one was about Tokyo. Put simply, every request carries everything it needs, and my MCP server keeps the same rule — no remembered "current city," so every tool call brings its own parameters.

## b. MCP Capability Mapping

MCP is a standard protocol that lets an AI application discover and use capabilities outside itself. My server offers three kinds: **tools**, functions the model can call; **resources**, read-only data at an address; and **prompts**, templates that guide the model before it calls anything.

### Tools (@tool)

| Tool | Parameters (input schema) | Returns |
|---|---|---|
| `search_city` | `name` (required, 2–80 characters), `count` (1–10, default 5) | List of matches: name, country, admin1, latitude, longitude, timezone |
| `get_current_weather` | `latitude` (number, required), `longitude` (number, required), `temperature_unit` (optional, celsius/fahrenheit, default fahrenheit) | Temperature, apparent temperature, humidity, precipitation, weather code and plain-language label, wind |
| `get_hourly_forecast` | `latitude`, `longitude` (required), `hours` (1–48, default 24), `temperature_unit` (optional) | A list of hours: time, temperature, precipitation probability, weather label |
| `get_daily_forecast` | `latitude`, `longitude` (required), `days` (1–16, default 7), `temperature_unit` (optional) | A list of days: date, high, low, precipitation, sunrise, sunset, weather label |
| `get_weather_summary` | `city` (string, required), `temperature_unit` (optional) | Location, current conditions, and today's high/low in one call — for "what's the weather in X" |
| `add_favorite` | `name` (string, required), `latitude`, `longitude` (required), `temperature_unit` (optional) | The saved favorite with its new id (POST /api/favorites) |
| `update_favorite` | `id` (required), `name` (optional), `temperature_unit` (optional) | The updated favorite (PUT /api/favorites/{id}) |
| `remove_favorite` | `id` (required) | A confirmation message (DELETE /api/favorites/{id}) |

### Resources (@resource)

Resources are read-only:

| Resource URI | What it gives the model | Maps to |
|---|---|---|
| `weather://forecast/{latitude},{longitude}` | Current conditions plus the 7-day outlook for fixed coordinates | `GET /v1/forecast` (combined call) |
| `weather://favorites` | The user's saved favorite cities | `GET /api/favorites` |
| `weather://codes` | The WMO weather code table (0 = clear, 61 = rain) with plain-language labels | No API call — the server holds this table itself; it never changes |

### Prompts (@prompt)

| Prompt | Arguments | What it does |
|---|---|---|
| `daily_weather_briefing` | `city` (required), `temperature_unit` (optional) | Has the model call `get_weather_summary` and `get_daily_forecast` and present a short briefing: current conditions, today's high/low, rain chance |
| `outdoor_plan_check` | `city` (required), `activity` (required, free text, like "training session") | Has the model pull the hourly forecast and judge the plan: best time window, rain risk by hour |
| `compare_cities` | `city_a`, `city_b` (required) | Tells the model to fetch summaries for both cities and lay them side by side |

### How MCP itself works in this design

Underneath, MCP messages follow the **JSON-RPC 2.0** standard. JSON-RPC is a simple message format: each message is JSON, names a method (like `tools/call`), and carries the parameters; the answer comes back with the same id as the request, so the two sides never mix up which answer belongs to which question. The resource URIs let the model request exactly one fragment of data: an address like `weather://forecast/33.95,-118.24` asks for that one forecast, not everything the server knows.

For transport, my primary choice is **stdio**: the host starts my server as a local process and talks through standard input and output. No open port and nothing on the network — the simplest, safest first transport. MCP also offers a streamable HTTP transport, where the server runs as a web service other machines can reach; I would add that only later, since a network-facing server needs authentication first.

## c. Interaction Data Flow

Here is the sequence when a user asks a question. First, the user asks the **MCP host** — the AI application they are talking to — something in plain language, like "Will it rain in Spartanburg tomorrow?" Second, the host's **MCP client**, which listed my tools at connect time, picks a tool and sends a `tools/call` message as JSON-RPC. Third, my **MCP server** checks the inputs against the tool's schema; if they are wrong, the error goes straight back and no network call is made. Fourth, the tool calls my REST API with an asynchronous httpx request, and the REST layer calls Open-Meteo — geocoding first if a city name was given, then the forecast, which needs the geocoding's coordinates. Lastly, the server trims the response to the fields the tool promises, adds the plain weather label, and sends the result back for the host to present.

The tools use **httpx** in its async form, so one slow call does not freeze or block the server. Statelessness shows up here directly — every tool execution is independent and relies only on the parameters in that one call. If the model wants Fahrenheit, it says so in that call; the server remembers no last city or unit.

Here is one tool in code, in the short-comment style of my other projects:

```python
from fastmcp import FastMCP
import httpx

mcp = FastMCP("weatherfetch")

# Get the current weather for one location
@mcp.tool(description="Current weather for a latitude and longitude, with a plain weather label.")
async def get_current_weather(latitude: float, longitude: float, temperature_unit: str = "fahrenheit") -> dict:
    # Check coordinates before any network call
    if not -90 <= latitude <= 90 or not -180 <= longitude <= 180:
        return {"error": "latitude must be -90 to 90 and longitude -180 to 180"}
    # Ask Open-Meteo for the current conditions
    async with httpx.AsyncClient() as client:
        response = await client.get(
            "https://api.open-meteo.com/v1/forecast",
            params={"latitude": latitude, "longitude": longitude,
                    "current": "temperature_2m,apparent_temperature,relative_humidity_2m,weather_code,wind_speed_10m",
                    "temperature_unit": temperature_unit},
        )
    # Keep only the promised fields
    current = response.json()["current"]
    return {"temperature": current["temperature_2m"], "weather_code": current["weather_code"]}
```

The type hints are the input schema — FastMCP builds it from the hints and the description, so the description must say clearly what the tool does and returns.

**Mapping responses and handling errors.** Open-Meteo's JSON is bigger than any single question needs, and it uses its own field names, like `temperature_2m`. My server maps it into the tool's smaller format: keep only the promised fields, rename them plainly (`temperature_2m` becomes `temperature`), and add the plain-language label next to the weather code, so the model gets "Light rain," not just 61. For errors, the model always gets something readable. If the REST API returns a 500, the server sends back no stack trace — it returns a plain string like: "The weather service returned an error (500) and could not answer. Try again in a moment." A missing city is an answer, not a crash, and a timeout becomes a message that the service could not be reached.

## d. Prompt Context & Parameter Extraction

In the Module 4 app, a form did this job: it collected the city name and checked it before any fetch happened. In an MCP design there is no form, so the prompts do the collecting instead. Put simply, the prompt is the form, except the conversation fills it in.

The prompts structure the conversation so the model gets the parameters the tools need. `daily_weather_briefing` tells the model to get the city first, then the unit if none was given, and only then call the summary tool. `outdoor_plan_check` tells it to pull the city, activity, and time window out of what the user said — "training tomorrow morning" gives an activity and a morning window to check. For a favorites change, the prompt first has the model read `weather://favorites`, so it asks "which favorite do you mean?" from the real list instead of guessing an id. When a needed parameter is missing, the instruction is to ask the user, not to invent a value.

Validation then happens a second time inside the tools, because a prompt can guide the model but cannot guarantee what the model sends. Each tool checks its inputs against its schema and my Module 4 rules: a city name must be 2 to 80 characters and contain letters, coordinates must be in range, days must be between 1 and 16. If the model sends malformed data, the tool returns a friendly error message naming the field and the rule — "days must be between 1 and 16; you gave 40" — so the model can fix its own call and try again.

**Resource safety** is the separation between these two halves. Prompts only request information, and resources only read. Only tools touch the API, and only the three favorites tools change state — `add_favorite` creates (POST), `update_favorite` updates (PUT), `remove_favorite` deletes (DELETE) — while every weather tool is a retrieval (GET). Keeping it separated means a prompt template can never delete a favorite by accident; the model changes something only by deliberately calling the tool built for that change.

## e. Technology Stack

| Piece | Choice | Why |
|---|---|---|
| Language | Python | Used all through this course |
| MCP framework | FastMCP, built on the official MCP Python SDK | Gives me the `@tool`, `@resource`, and `@prompt` decorators instead of hand-written protocol messages |
| HTTP calls | httpx | Supports the async requests the tools need |
| Data models and validation | Pydantic | Validation library from Modules 4 and 5 |
| Favorites storage | A small local JSON file | A short list of cities; a file is enough |
| Testing | pytest, plus the MCP inspector as a test client | pytest from the Module 6 exercises; the inspector calls tools by hand |
| Transport | stdio first | No port, no network exposure, started by the host as a local process |

## f. Implementation Steps

1. **Project setup and environment.** Create the project, set up the Python environment, install FastMCP and httpx, and run the smallest example server over stdio to watch a host connect, list, and call.
2. **REST client layer.** Write the geocoding and forecast functions first, with validation and error handling, tested on their own — the Module 4 design in Python. Add the favorites endpoints against the local JSON file.
3. **Tool implementation.** Wrap the retrieval functions as tools: `search_city`, `get_current_weather`, `get_hourly_forecast`, `get_daily_forecast`, then `get_weather_summary`, which chains the two together. Add the favorites tools last — they are the only ones that change anything.
4. **Resource definitions.** Add `weather://forecast/{latitude},{longitude}`, `weather://favorites`, and the `weather://codes` table.
5. **Prompt templates.** Add the three prompts, each written to gather its parameters before any tool is called.
6. **Integration testing with an MCP test client.** Connect with the MCP inspector over stdio and confirm the listing calls return everything with valid schemas. Call each tool with known inputs — Spartanburg, SC is my test case — and compare the numbers against the raw Open-Meteo JSON for the same request; they have to match. Then test the failure cases on purpose: a misspelled city, a latitude of 999, days set to 40. Each one should come back as a readable message, not a crash.
7. **Final review and documentation of the server contract.** Write the README with this plan's tool, resource, and prompt tables, how to start the server, and the host configuration a user pastes to connect it. Note where the built server differs from the plan, and why.

## Closing

The lesson I took away from this assignment is that the weather data never changed. In Module 4 a person asked through a form; here a model asks through tools. Underneath, it is the same Open-Meteo API and the same REST ideas — resources with addresses, requests that carry everything they need. What changed is the interface layer in the middle — that is what interoperability has meant in every module of this course: each layer only knows the one below it through a defined interface.
