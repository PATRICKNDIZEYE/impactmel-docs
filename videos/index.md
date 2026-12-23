# Video guides

<p class="lead">Narrated walkthroughs of the main tasks, recorded in the current interface. Each one follows a person in the demonstration workspace from start to finish.</p>

<script setup>
const base = 'https://media.impactmel.com/videos/roles/2026-12'
const videos = [
  ['01-owner-sets-up', 'Set up a new organisation', 'Owner', 'Choose a plan, sign up, verify the email, name the organisation, then set the logo, currency, reporting calendar and first colleague.'],
  ['02-admin-roles', 'Create a role and give someone two', 'Organisation admin', 'A role with only the permissions the job needs, and an M&E officer who also manages a project and switches between the two.'],
  ['03-me-officer-framework', 'Set up a project and its results framework', 'M&E officer', 'A new project, its impact, outcome and output, an indicator, and targets by period split by sex.'],
  ['04-me-officer-builds-form', 'Build a form that writes into an indicator', 'M&E officer', 'A home visit form with an indicator value, a choice with Other, a photo as proof, a preview and a link for the field team.'],
  ['05-field-officer-submits', 'Send figures from a phone', 'Field officer', 'Fill in a visit form with a photo, send the figure, then correct one that came back, with the register attached.'],
  ['13-offline', 'Collect data with no signal', 'Field officer', 'Open a survey offline, register a new person, save the answers on the phone, and let everything send itself when the signal returns.'],
  ['06-me-officer-reviews', 'Review, return and approve figures', 'M&E officer', 'Return a figure with a clear reason, ask a colleague to look at another, and approve it with its full history kept.'],
  ['17-data-checks', 'Find mistakes and correct them', 'M&E officer', 'Data checks for missing, repeated and unlikely figures, and a correction to an approved figure that a second person agrees.'],
  ['12-register-people', 'Register people and count each one once', 'M&E officer', 'Add a household and a person, catch a duplicate before it is saved, merge one that got through, and count who you reached.'],
  ['14-tracking-table', 'Read the tracking table and change a target', 'M&E officer', 'Every indicator with its target and actual by quarter, a target changed with the reason kept, and the table in Excel or PDF.'],
  ['15-strategy-donors', 'One set of figures for your strategy and every donor', 'M&E officer', "Projects linked to the strategic plan, a donor's logframe in its own wording and periods, and the download for the report."],
  ['16-learning', 'Act on results and keep the lesson', 'M&E officer', 'Answer an off-track result with a decision and a follow-up action, then record what the team learned.'],
  ['07-pm-tracks-work', 'Track activities and deadlines', 'Programme manager', "This week's activities, progress against target, marking work done, and the deadlines that are late."],
  ['08-director-reports', 'Read the portfolio and send the donor report', 'Director', "The portfolio on one screen, an indicator's full history, a quarterly donor report from approved figures, a PDF and a read-only link."],
  ['09-kobo-import', 'Import submissions from KoboToolbox', 'Integrations', 'Connect a Kobo account, map a question to an indicator with a breakdown, and import visits as drafts for review.'],
  ['10-dhis2', 'Bring figures in from DHIS2 and send them back', 'Integrations', 'Connect to DHIS2, match its numbers to indicators, import a quarter as a draft, and send approved figures back.'],
  ['11-ai-assistant', 'AI that works from your own data', 'AI assistant', 'A form drafted from a description, a framework drafted from a proposal, a flagged figure in review, and a report narrative from approved figures.'],
]
</script>

<div class="videos">
  <figure v-for="[slug, title, role, blurb] in videos" :key="slug">
    <video controls preload="none" playsinline :poster="`/videos/${slug}-poster.jpg`">
      <source :src="`${base}/${slug}-720.mp4`" type="video/mp4" media="(max-width: 800px)" />
      <source :src="`${base}/${slug}-1080.mp4`" type="video/mp4" />
      <track kind="captions" srclang="en" label="English" :src="`/videos/${slug}.vtt`" />
    </video>
    <h3>{{ title }}</h3>
    <p><strong>{{ role }}.</strong> {{ blurb }}</p>
  </figure>
</div>

The videos show the demonstration workspace. Its people and figures are invented.
