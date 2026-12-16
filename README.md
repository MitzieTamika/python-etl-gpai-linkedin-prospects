# Capstone Project Overview

## 1. Project Objective

The project integrates LinkedIn outreach, connection, messaging, meeting
and commercial outcome data to provide a consolidated view of the
prospect journey. The objective is to measure progression through the
sales funnel, identify where prospects drop off, and examine outreach,
engagement and company characteristics associated with commercial
outcomes.

The final analytical dataset, `prospect_summary.csv`, is designed to
contain one row per invited prospect.

## 2. Data Architecture

The project uses the following source datasets:

  -----------------------------------------------------------------------
  Source dataset          Source grain            Purpose
  ----------------------- ----------------------- -----------------------
  Invitations             One row per invitation  Identifies outgoing
                                                  invitations sent by the
                                                  designated outreach
                                                  individual during the
                                                  project date range.

  Connections             One row per connection  Provides prospect
                                                  profile details,
                                                  including LinkedIn URL,
                                                  name, email, company,
                                                  position and connection
                                                  date.

  Messages                One row per original    Provides message
                          message                 sender, recipient,
                                                  date, subject and
                                                  content for engagement
                                                  analysis.

  Meetings attended       One row per meeting     Provides attended
                          event                   meeting records and
                                                  related invitee and
                                                  event details.

  Meetings canceled,      One row per meeting     Provides other meeting
  rescheduled or no-show  event                   outcomes and related
                                                  event details.

  Qualified commercial    One row per             Provides qualification,
  outcomes                commercially tracked    proposal stage,
                          prospect                proposal sent, deal
                                                  status and commercial
                                                  outcome information.
  -----------------------------------------------------------------------

The processing pipeline produces supporting prospect-, message- and
meeting-level datasets before consolidating the prospect-level metrics
into `prospect_summary.csv`.

## 3. ETL and Joining Strategy

### 3.1 Invitation and connection processing

-   Filter invitation records to outgoing invitations sent by the
    designated outreach individual within the project date range.
-   Exclude invitation records without a usable invitee LinkedIn profile
    URL.
-   Derive invitation-note features, including whether a note was
    included and its character and word counts.
-   Group invitations by invitee LinkedIn profile URL to calculate the
    number of invitations and the earliest invitation date.
-   Prepare the Connections dataset as a LinkedIn URL lookup and remove
    exact duplicate rows.
-   LEFT JOIN the invitation summary to Connections using the invitee
    LinkedIn URL and connection profile URL.
-   Derive connection acceptance and time-to-connect measures where the
    required dates are available.

Output: `prospects.csv` --- one row per invited prospect.

### 3.2 Message processing

-   Split messages with multiple recipient profile URLs into individual
    recipient associations.
-   Identify outgoing messages using the designated outreach
    individual's profile URL as the sender.
-   Identify incoming messages where the designated outreach
    individual's profile URL appears as a recipient.
-   Associate each message with the relevant prospect LinkedIn URL.
-   INNER JOIN message associations to the invited-prospect population
    so that only invited prospects are included.
-   Retain message-level records for detailed analysis.
-   Filter to messages on or after the prospect's connection date for
    post-connection engagement analysis.
-   Aggregate message activity by prospect, including first outgoing
    message, first prospect reply, time to first reply, follow-up count
    and incoming/outgoing message counts.

Outputs: - `prospect_messages_exploded.csv` --- message-to-prospect
detail. - `prospect_messages_summary.csv` --- aggregated message metrics
by prospect.

### 3.3 Meeting processing

-   Combine the attended meeting export with the canceled, rescheduled
    and no-show export.
-   Standardize meeting identifiers and date fields.
-   Derive booking, attendance, cancellation and no-show indicators.
-   Identify event IDs appearing in both exports and flag them as
    possible rebooks.
-   Deduplicate meeting records by meeting ID, retaining the preferred
    source record.
-   Match meetings to prospects using exact email address first. Where
    email matching is unavailable, use exact first and last name only
    when the full name uniquely identifies one prospect.
-   Retain unmatched meeting records for review rather than forcing an
    uncertain match.
-   Aggregate matched meeting activity by prospect before joining it to
    the prospect-level dataset.

Outputs: - `meetings_matched.csv` --- one row per deduplicated meeting,
including match method and certainty. - `prospect_meetings_summary.csv`
--- meeting metrics aggregated by prospect.

### 3.4 Commercial outcome processing

-   Load the qualified commercial outcome records.
-   Standardize the manually researched LinkedIn profile URL.
-   Separate records with missing LinkedIn URLs for manual review.
-   Validate that usable LinkedIn URLs are unique before matching.
-   LEFT JOIN commercial outcome fields to the prospect-level dataset
    using LinkedIn URL.

Commercial fields include qualification, proposal stage reached,
proposal sent, current deal status, primary lost/hold reason and highest
commercial stage.

### 3.5 Final consolidation

The final `prospect_summary.csv` is created by enriching the prospect
master with aggregated message metrics, meeting metrics and commercial
outcome fields. Each supporting branch is aggregated to prospect level
before joining. LEFT JOINs preserve the invited-prospect population even
when a prospect has no recorded message, matched meeting or commercial
outcome.

## 4. Data Modelling Principles

-   **Final grain:** one row per invited prospect in
    `prospect_summary.csv`.
-   **Primary prospect key:** LinkedIn profile URL wherever available.
-   **Preserve the prospect population:** use LEFT JOINs when adding
    connection, message, meeting and commercial information to the
    prospect master.
-   **Avoid row multiplication:** aggregate one-to-many message and
    meeting records to prospect level before joining them to the final
    summary.
-   **Use controlled meeting matching:** match by exact email first,
    then by a unique exact full name; retain ambiguous or unmatched
    records for review.
-   **Distinguish missing from zero:** zero indicates that an applicable
    activity count is zero; missing indicates that a value is
    unavailable or not applicable.
-   **Interpret derived indicators carefully:** a possible rebook flag
    based on an event ID appearing in both exports is a proxy and does
    not independently confirm that a meeting was rebooked.
-   **Interpret sentiment appropriately:** message sentiment polarity
    describes textual tone and should not be treated as a direct measure
    of buying intent or likelihood to convert.

## 5. Final Prospect Funnel

The consolidated dataset supports analysis of prospect progression
through the available stages of the business development funnel:

1.  Invitation sent
2.  Connection accepted
3.  Message sent
4.  Prospect reply received
5.  Follow-up activity
6.  Meeting booked
7.  Meeting attended, canceled or marked as no-show
8.  Commercial qualification and proposal progress
9.  Deal outcome, where available

Not every prospect has a record at every stage. The funnel should
therefore be interpreted using the available source records and the
matching rules described above. The analysis is descriptive: observed
relationships and patterns do not establish that a particular outreach
activity or company characteristic caused a commercial outcome.
