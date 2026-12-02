# SessionKeep for Claude Code

SessionKeep keeps what you and Claude said in your projects on your own computer. Later sessions
can search it, pick up where work stopped, and receive the standing instructions you approved,
word for word. Nothing leaves your computer unless you set up sharing yourself.

## Install

In Claude Code, run:

    /plugin marketplace add mlbd/sessionkeep-plugin
    /plugin install sessionkeep@sessionkeep

Then start a new session.

## Start remembering a project

Nothing is saved until you register a project. Open the dashboard with:

    /sessionkeep:dashboard

It opens in your browser, on this computer only. Add the project's folder under Projects. From
then on its sessions are kept, and Claude can use them through the recall, resume, remember and
research skills.

## Moving from the npm package

If you used `npm install -g sessionkeep` before, the old plugin keeps working and this
one saves nothing while the old one is on, so no session is saved twice. The dashboard's Home page
shows a card, "Finish moving to the plugin": press its button to turn the old plugin off and remove
its copy, then remove the npm package with the command the card shows.

## More

Source, licence and documentation: https://github.com/mlbd/sessionkeep
