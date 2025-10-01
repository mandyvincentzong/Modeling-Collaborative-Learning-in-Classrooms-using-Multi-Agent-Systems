# Modeling-Collaborative-Learning-in-Classrooms-using-Multi-Agent-Systems

Vincent Zhang, Weiwei Zong, 10/1/2025

## Abstract

This project explores the application of multi-agent systems in education by simulating collaborative learning dynamics in a classroom. Student agents are modeled with individual knowledge levels and can improve through self-study or peer collaboration. A teacher agent is introduced to guide weaker students, simulating real-world intervention. Using the Mesa agent-based modeling framework, we compare scenarios with and without teacher intervention. Results show that collaborative learning accelerates knowledge acquisition, and teacher intervention further reduces inequality among students, highlighting the potential of agent-based systems for educational research and practice.

## 1. Introduction

Education increasingly leverages intelligent systems to personalize learning and improve outcomes. Traditional adaptive learning systems focus on individual learners, but classrooms are inherently multi-agent environments where students interact, collaborate, and compete.

This project investigates how student-student collaboration and teacher interventions can be modeled in an agent-based system. We aim to answer:
Does collaboration among student agents improve overall knowledge compared to self-study?
Does the addition of a teacher agent reduce inequality in student outcomes?

## 2. Related Work

Intelligent Tutoring Systems (ITS): Focus on individual learner adaptation.
Multi-Agent Simulations in Education: Used to study group dynamics and collaboration.
Classroom Modeling: Research shows collaborative learning enhances engagement and retention, but requires teacher guidance.

## 3. Methodology
### 3.1 Model Design

StudentAgent: Has attributes knowledge, learns via:
Self-study (small probability of improvement).
Peer collaboration (can gain knowledge if interacting with more knowledgeable peer).

TeacherAgent: Monitors the class and boosts the weakest student each step.

ClassroomModel: Collects metrics:
Average knowledge (mean learning level).
Knowledge variance (inequality of learning).

### 3.2 Scenarios

Self-study + Peer Collaboration
Self-study + Peer Collaboration + Teacher Intervention

### 3.3 Simulation Setup

Framework: Python + Mesa.
Number of students: 20.
Simulation length: 30 steps.
Initial knowledge: Randomized between 0 and 5.

## 4. Results
### 4.1 Average Knowledge Growth

<img width="842" height="470" alt="education_agent_knowledge_acquisition" src="https://github.com/user-attachments/assets/82b48e6c-41fd-46f4-9e05-19ac520d554e" />

Without teacher: Steady improvement, but slower.
With teacher: Faster improvement in average knowledge.

### 4.2 Knowledge Variance

<img width="846" height="470" alt="education_agent_knowledge_variance" src="https://github.com/user-attachments/assets/afdca150-6c27-4dae-8d4b-601d952bbe90" />

Without teacher: Variance remains relatively high (some students lag).
With teacher: Variance decreases, classroom becomes more equal.

## 5. Discussion

Collaboration helps: Students learn faster when knowledge can spread via peers.
Teacher improves equity: Weakest students benefit most from intervention.
Implication: Multi-agent simulations can help explore policies for collaborative learning strategies in real classrooms.

## 6. Extensions & Future Work

Add motivation levels to model disengagement.
Implement group-based learning led by teacher.
Compare competitive vs collaborative dynamics.
Validate simulation with real classroom data.
