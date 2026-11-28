# AWSN Incident Response Competition 2026

**Technical Investigation Portfolio | Incident Response | Security Analysis | Digital Forensics**

## 1. Overview

I participated in the **Australian Women in Security Network (AWSN) Incident Response Competition 2026**, a team-based cybersecurity exercise involving the investigation of a simulated security incident.

The competition provided an opportunity to apply incident response concepts in a practical environment, including network traffic analysis, software artefact examination, endpoint investigation, evidence correlation and incident reporting.

I worked both independently and collaboratively with teammates to analyse technical evidence, investigate suspicious activity and contribute to incident findings and reporting.

**Key areas of experience:**

- Network traffic and security log analysis
- Software artefact examination using ILSpy
- Endpoint investigation using Elasticsearch/Kibana
- Incident timeline reconstruction and evidence correlation
- Technical reporting and executive communication
- Team collaboration and evidence-based investigation

## 2. Investigation Workflow

My investigation followed a structured approach, beginning with initial triage and progressing through technical analysis, evidence correlation and reporting.

```mermaid
flowchart TD
    A["Initial Triage<br/>Review investigation information"]
    B["Network Log Analysis<br/>Identify suspicious communication patterns"]
    C["Software Artefact Analysis<br/>Examine application behaviour"]
    D["Endpoint Investigation<br/>Analyse process and security events"]
    E["Evidence Correlation<br/>Validate findings and develop timelines"]
    F["Incident Reporting<br/>Communicate findings and recommendations"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F

    classDef initial fill:#23395B,stroke:#5DADE2,color:#FFFFFF
    classDef analysis fill:#563D7C,stroke:#B39DDB,color:#FFFFFF
    classDef correlation fill:#087E89,stroke:#80CBC4,color:#FFFFFF
    classDef reporting fill:#17629A,stroke:#90CAF9,color:#FFFFFF

    class A initial
    class B,C,D analysis
    class E correlation
    class F reporting
```

*Figure 1: General investigation methodology. This diagram represents my learning workflow rather than the competition's original attack chain.*

## 3. Technical Investigation Methodology

### Phase 1 — Initial Triage and Network Log Analysis

I began by reviewing the available investigation information and network traffic logs to understand the reported suspicious activity.

The evidence included network records in different CSV formats, requiring me to understand and compare log structures before correlating events.

**Investigation approach:**

1. Reviewed timestamps, source and destination information, destination ports, HTTP methods, request paths and response codes.
2. Identified equivalent fields across different log formats to support consistent analysis.
3. Examined outbound network activity for unusual destinations and recurring communication patterns.
4. Compared timestamps and request characteristics across multiple data sources.
5. Documented suspicious observations requiring further investigation.

**What I learned:**

This phase strengthened my understanding of network log analysis, identifying potentially suspicious communication patterns and correlating events across different data sources.

It also reinforced the importance of distinguishing unusual behaviour from confirmed malicious activity.

### Phase 2 — Software Artefact Examination and Code Analysis

I examined software artefacts to better understand potentially unauthorised application behaviour.

This involved extracting and exploring container image contents and examining .NET assemblies using ILSpy.

**Investigation approach:**

1. Extracted and explored the available container image structure.
2. Identified relevant application files and .NET assemblies.
3. Used ILSpy to navigate application classes and methods.
4. Examined background execution behaviour, network communication routines and data handling operations.
5. Compared observations from the code with patterns identified during network log analysis.

**What I learned:**

Working with ILSpy was initially challenging because I had limited experience analysing decompiled .NET applications.

This investigation helped me understand how to navigate unfamiliar code, interpret application functionality and identify potentially suspicious behaviour.

It also improved my understanding of software supply-chain security risks and the importance of analysing application behaviour alongside other evidence.

### Phase 3 — Endpoint Investigation Using Elasticsearch/Kibana

I used Elasticsearch/Kibana to investigate suspicious endpoint activity through security event searches and filtering.

**Investigation approach:**

1. Reviewed available event data and relevant fields.
2. Filtered security events associated with suspicious activity.
3. Examined process execution evidence and network communication records.
4. Compared timestamps to understand the sequence of events.
5. Investigated possible relationships between endpoint and network activity.
6. Identified gaps where additional evidence would be needed to validate findings.

**What I learned:**

One of the main challenges was correlating endpoint activity with network communications.

For example, suspicious process execution and network activity occurring around the same time may indicate a possible relationship, but timestamps alone cannot establish that one caused the other.

This helped me understand the importance of evidence validation and documenting investigative limitations.

### Phase 4 — Incident Timeline and Evidence Correlation

I worked on correlating observations from different evidence sources to understand the sequence of suspicious activities.

**Investigation approach:**

- Compared timestamps across available logs and artefacts.
- Identified significant events and recurring activity.
- Organised relevant observations chronologically.
- Evaluated potential relationships between endpoint, network and application evidence.
- Distinguished confirmed findings from hypotheses requiring further investigation.

**What I learned:**

Building an incident timeline involves more than arranging events by timestamp.

Each event must be evaluated for relevance, supported by available evidence and considered within the broader investigation.

I learned to avoid assuming that two events were directly connected simply because they occurred close together.

### Phase 5 — Incident Reporting and Stakeholder Communication

The competition involved communicating investigation findings through different types of incident reports.

I contributed to reviewing and updating team reports, including situation reports (SITREPs) and executive briefings.

**My contribution:**

- Reviewed technical findings and supporting observations.
- Updated report content to improve clarity and reflect investigation findings.
- Contributed to discussions about incident impact, response actions and recommendations.
- Collaborated with teammates to communicate findings and distinguish confirmed information from uncertainties.

**What I learned:**

A significant learning experience was understanding how different incident reports should be structured and what information belongs in each section.

| **Report type**                | **Primary purpose**                                  | **Typical content**                                                                                 |
| ------------------------------ | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Technical investigation report | Document technical analysis and supporting evidence  | Investigation scope, evidence, analysis, findings, limitations and recommendations                  |
| Situation Report (SITREP)      | Communicate the current incident status              | Current situation, confirmed findings, potential impact, response progress and immediate priorities |
| Executive briefing             | Support leadership understanding and decision-making | Business impact, significant risks, recovery priorities, recommendations and decisions required     |

This experience improved my understanding of how technical findings must be adapted for different audiences.

It also reinforced the importance of concise, accurate and evidence-based communication during incident response.

## 4. Investigation Methodology Summary

The following table summarises the main investigation activities and their objectives.

| **Investigation phase** | **Analysis performed**                                                  | **Objective**                                                          |
| ----------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Initial triage          | Reviewed available evidence and network log structures                  | Understand the reported activity and identify investigative priorities |
| Network analysis        | Examined timestamps, destinations, HTTP requests and recurring patterns | Identify suspicious communication behaviour                            |
| Software analysis       | Examined .NET assemblies, classes and application methods               | Understand potentially unauthorised application functionality          |
| Endpoint investigation  | Searched and filtered security events using Elasticsearch/Kibana        | Investigate suspicious process and network activity                    |
| Evidence correlation    | Compared events and supporting observations across data sources         | Develop timelines and validate investigative hypotheses                |
| Incident reporting      | Reviewed and updated technical findings and reports                     | Communicate investigation status, impact and recommendations           |

## 5. Tools and Technologies

| **Tool / Technology** | **How I used it**                                                 |
| --------------------- | ----------------------------------------------------------------- |
| Elasticsearch/Kibana  | Searching, filtering and correlating endpoint and security events |
| ILSpy                 | Examining .NET assemblies and understanding application behaviour |
| 7-Zip                 | Extracting and exploring investigation artefacts                  |
| CSV log analysis      | Reviewing network activity and comparing log data                 |
| Incident timelines    | Organising significant events and correlating observations        |
| Incident reporting    | Documenting findings and communicating technical information      |

## 6. Key Challenges and Lessons Learned

**Challenge 1 — Analysing unfamiliar code**

Understanding decompiled .NET application code in ILSpy required learning how to navigate classes, methods and application execution flows.

*Key learning:* Improved my ability to examine unfamiliar application behaviour and relate code-level observations to other investigation findings.

**Challenge 2 — Correlating endpoint and network evidence**

Establishing reliable relationships between suspicious processes and network communications was challenging when supporting evidence was limited.

*Key learning:* Recognised the importance of multiple evidence sources, careful hypothesis validation and avoiding unsupported conclusions.

**Challenge 3 — Understanding incident reporting requirements**

I initially found it challenging to determine how to structure different reports and decide which findings belonged in each section.

*Key learning:* Developed a better understanding of the differences between technical investigation reports, SITREPs and executive briefings, and how to tailor communication to the intended audience.

**Challenge 4 — Working collaboratively**

The investigation required coordinating findings, reviewing evidence and discussing technical observations with teammates.

*Key learning:* Strengthened my communication, teamwork and documentation skills while learning how collaborative analysis supports incident response.

## 7. Skills Developed

- Incident response and investigation fundamentals
- Network traffic and security log analysis
- Endpoint security event investigation
- Elasticsearch/Kibana log searching
- .NET application examination using ILSpy
- Event correlation and incident timeline reconstruction
- Evidence-based analysis and hypothesis validation
- Software supply-chain security awareness
- Technical documentation and incident reporting
- Team collaboration and problem-solving

## 8. Reflection

Participating in the AWSN Incident Response Competition 2026 was a valuable opportunity to apply cybersecurity knowledge in a practical, team-based investigation environment.

The experience strengthened my understanding of how security incidents are investigated using different evidence sources, from network logs and endpoint events to software artefacts.

My biggest technical learnings were analysing unfamiliar application code, correlating endpoint and network evidence, and understanding how to structure incident reports for different audiences.

Most importantly, I learned that effective incident response requires more than identifying suspicious activity. It involves validating evidence, recognising investigative limitations, communicating findings clearly and working collaboratively to support informed response decisions.

This experience has further motivated me to develop my practical skills in Security Operations, incident investigation and digital forensics.

## 9. Confidentiality Statement

This portfolio documents my personal investigation methodology, technical learning and participation in the AWSN Incident Response Competition 2026.

It does not reproduce original competition scenarios, confidential information, investigation datasets, screenshots, source code, indicators of compromise or competition artefacts.

The investigation workflow and methodology tables are independently written summaries of my learning experience.

This portfolio is not an official AWSN investigation report or an endorsement by AWSN.
