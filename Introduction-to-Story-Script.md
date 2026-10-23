## Prompt-to-Story Engine

Wayobot includes a Story Engine that transforms prompts into interactive conversation flows using Story Script.

Instead of building every interaction from scratch, you can describe the experience you want and use a structured prompt to generate a flow with:

- **Branching Conversations** — Connect scenes using keywords and choices.
- **Variables & Progress Tracking** — Track stamps, points, discoveries, and collected items.
- **Conditional Paths** — Unlock special content based on user progress.
- **Random Events** — Add variety through alternative scenes and unexpected encounters.
- **Interactive Experiences** — Build virtual receptionists, tourism guides, educational activities, treasure hunts, and branching stories.

Generated flows can run on Wayobot's conversation engine, turning simple prompts into interactive experiences without having to build a full game from scratch.

**From a prompt to a flow. From a flow to an experience.**

# Create a Virtual Receptionist with Prompt Templates and Story Script

**Turn an Audio Guide into an Interactive Experience**

Many tourist attractions, museums, and educational venues use audio guides or QR codes to provide information to visitors. However, these experiences are often limited to one-way communication.

**Story Script** offers a way to transform this content into a *Virtual Receptionist* that can interact with visitors, guide them through different routes, track collected rewards, and deliver gamified experiences — without requiring a full game development project.

The experience can run on websites, kiosks, touchscreens, mobile devices, or even interactive audio guides that respond to visitors' choices.

## Core Concept

Instead of writing an entire application from scratch, venue operators can use predefined prompt templates to instruct AI to generate Story Script automatically.

These prompts define a consistent set of scripting rules, including:

- **Entity Segmentation** — Organize content into individual entities.
- **Keyword Navigation** — Connect scenes and destinations using keywords.
- **Choice Menus** — Let visitors choose where to go next.
- **Progress Tracking** — Accumulate points, stamps, and rewards.
- **Random Events** — Introduce variety through unexpected encounters.
- **Conditional Paths** — Unlock special content based on visitor progress.

Using a shared format allows AI to generate scripts for different venues and experiences.

## Prompt Template: Interactive Tourism Guide

This prompt template is designed to create interactive tour guides using Story Script.

### Introduction

Begin with a brief introduction to the venue, then continue to `scene1`.

### Keyword Navigation

Each entity can have a keyword that identifies it and connects it to other parts of the experience.

```text
hall1,
Welcome to the Prehistoric Exhibition Hall.
```

### Choice System

Visitors can choose their own routes through the experience.

```text
- Visit the next hall, hall2
- Return to the lobby, lobby
```

### Variable System

Variables can track visitor activities and progress, such as:

- `#stamp`
- `#knowledge`
- `#photo`
- `#badge`
- `#souvenir`

For example:

```text
- Collect a stamp #stamp+, templeZone
```

### Conditional Branches

Special content can be unlocked when a variable meets a specified condition.

```text
secretRoom gt3,
Congratulations! You have collected enough stamps to unlock this room.
```

### Random Events

Multiple entities with the same keyword can be used to introduce random events.

```text
birdEvent,
You have spotted a flock of rare migratory birds.

birdEvent,
You have arrived just in time to watch the staff feed the animals.
```

### Fallback Menu

A fallback entity can provide guidance when no other condition matches.

```text
Try exploring another area.
```

## Example Applications

### Museums

- Collect stamps at different exhibits using `#stamp`.
- Learn about exhibits and historical artifacts using `#knowledge`.
- Unlock hidden rooms after collecting enough stamps.
- Add quizzes and treasure hunts.

### National Parks

- Collect wildlife photographs using `#photo`.
- Earn explorer badges using `#badge`.
- Encounter random wildlife events.
- Unlock special nature trails.

### Temples and Historical Sites

- Learn about history and cultural heritage using `#knowledge`.
- Collect stamps at different locations using `#stamp`.
- Unlock special routes or additional stories.
- Integrate the experience with an audio guide.

### Zoos

- Discover and photograph animals in different zones.
- Collect explorer badges using `#badge`.
- Encounter random animal-feeding activities.
- Add missions for children and families.

### Aquarium Discovery

- Learn about marine life.
- Collect photographs using `#photo`.
- Unlock special exhibition areas.
- Encounter random fish-feeding show events.

### Floating Markets and Local Communities

- Collect souvenirs using `#souvenir`.
- Track visited shops using `#visited`.
- Encounter local performances and cultural activities.
- Unlock stories about the community's history.

## More Than a Game or Marketing Campaign

Story Script can support several types of experiences within the same scripting framework.

### Audio Guide

Guide visitors through a venue and present information in a structured sequence.

### Interactive Story

Allow visitors to choose their own paths and discover different outcomes.

### Treasure Hunt

Create activities that involve collecting stamps, finding landmarks, or completing missions.

### Gamification Platform

Reward visitors with badges, points, collectibles, and other incentives.

### Educational Platform

Encourage learning and exploration for children, students, and tourists.

### Smart City Experience

Connect museums, zoos, temples, markets, and other landmarks into a city-wide interactive guide.

## Key Benefits

- No need to develop a full game from scratch.
- Reuse a prompt template to generate scripts for different locations.
- Support both audio-guide and web-application experiences.
- Add gamification features with minimal scripting effort.
- Extend the experience with AI agents or chatbots.
- Design activities for visitors of different ages.
- Allow venue operators to create and update content without writing application code.

## Conclusion

Story Script is more than a story-authoring tool. It can serve as the foundation for a **Virtual Receptionist and Interactive Experience Platform** for museums, tourist attractions, zoos, national parks, and even future Smart City initiatives.

By combining prompt templates, structured scripting, and interactive navigation, venue operators can transform existing informational content into flexible, engaging experiences — without having to build a complete game or application from scratch.