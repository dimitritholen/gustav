> **Archived.** Built in August 2025 as a sprint orchestrator for Claude Code: it turns a product requirements document into researched, milestone-based tasks made of slash commands and Python helpers. It predates Claude Code's plugins and Skills (both October 2025) and its built-in task management (January 2026), which now cover much of this ground. Thanks to everyone who starred and forked it.

                   ██████   ██    ██  ███████  ████████   █████   ██    ██
                  ██        ██    ██  ██          ██     ██   ██  ██    ██
                  ██   ███  ██    ██  ███████     ██     ███████  ██    ██
                  ██    ██  ██    ██       ██     ██     ██   ██   ██  ██ 
                   ██████    ██████   ███████     ██     ██   ██    ████

                          A sprint orchestrator for Claude Code
                                  ---------------------

Welcome to Gustav, named after the legendary Orchestrator Gustav Mahler. This prompt framework is designed to turn your idea into an enterprise-grade application with lots of protection against over-engineering, feature creep, hallucinations and buggy code.

Gustav will pro-actively monitor progress and code quality, so you can focus on the features.

**Disclaimer:** This project is in beta. If you encounter any issues, please let me know!

## Installation

1. Open a terminal
2. Navigate to the folder you wish to use Gustav in
3. Run the command below

```bash
TEMP_DIR=$(mktemp -d) && git clone git@github.com:dimitritholen/gustav.git "$TEMP_DIR" && mkdir -p ./.claude && cp -r "$TEMP_DIR/.claude"/* ./.claude/ && rm -rf "$TEMP_DIR"
```

## The Sprint Planner

To start out you need a Product Requirements Document (PRD) detailing your application idea. You can place the document anywhere you like, as long as it is in the same project folder or one of its sub-folders.

Just run: 

```
/gustav:planner <PRD PATH>
```

If you need help with any of the commands, you can always run:

```
/gustav:help
```

Gustav will do a lot of research so your application will be developed using the latest technologies in the best framework(s) for your particular goal. It will also decide which 7 features are going to be in the MVP version. Don't worry, Gustav will not remove any features. Any feature that doesn't make the cut for the MVP will be safely stored in the ./tasks/deferred.json file to be picked up later.

![milestone](images/start.png)

![milestone](images/search.png)
*Parallel research agents*

## The programmer

Once the planner has created all the necessary files, all you need to do is run:

```
/gustav:executor [task-id]
```

You can either let Gustav pick the next task automatically, or specify a particular task ID if you want to work on something specific.

Sit back and relax. Gustav will do all the heavy lifting. Your application will be built on solid best practices, like Test Driven Development (TDD), code quality tools and more. 

## The Feature Enhancer

Now here's where things get really interesting. Let's say you're halfway through development and suddenly think "Oh man, I totally forgot about that cool feature!" or "What if we added this awesome thing?" Don't worry, Gustav has you covered.

```
/gustav:enhance [feature-description]
```

Just describe what you want to add and Gustav will intelligently figure out where it fits in your existing sprint plan. It will research any new technologies needed, analyze dependencies, and insert the new tasks in the perfect spots without breaking your milestone flow. It's like having a smart project manager who can reshape the plan on the fly while keeping everything organized and on track.

## The QA person

Now, most other frameworks are like a big black box. They keep developing hours on end and you really have no idea what is going on. Not Gustav. I have designed this framework with the human-in-the-loop as focal point. Gustav will not develop more than 3-4 tasks per milestone. Each milestone is a point in the development journey to start up the application and have a look. In fact, Gustav refuses to continue until you run the milestone validator:

```
/gustav:validator [milestone-id]
```

You can validate the current milestone automatically, or specify a particular milestone ID if needed.

![milestone](images/milestone.png)

The validator will run tests, do code quality checks, checks endpoints of APIs, visits websites to check error messages. 

## The Project Manager

Gustav also includes a burndown chart.

```
/gustav:velocity [sprint-id]
```

This will analyze the current sprint by default, or you can specify a particular sprint ID to review past performance.

![velocity](images/burndown.png)


## That Security Dude

And finally we have the security scanner:

```
/gustav:audit [scope: full|dependencies|code|config]
```

You can run a full security audit, or focus on specific areas like dependencies, code analysis, or configuration review.

This tool will check your application against a number of security compliance frameworks:

- OWASP Top 10 (2024)
- CWE/SANS Top 25
- PCI DSS (payment systems)
- GDPR (data privacy)
- SOC 2 Type II
- HIPAA (healthcare)
- ISO 27001/27002

And there you have it. This framework is in active development by me, Dimitri Tholen. It's a constantly evolving beast. I keep refining, testing,  evaluating, until I have created the ultimate autonomous AI coding team inside Claude Code.

Peace.

[LinkedIn](https://www.linkedin.com/in/dimitri-tholen-436825231)
