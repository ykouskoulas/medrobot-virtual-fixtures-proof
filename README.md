# Certified virtual force barriers for manipulator motion in a surgical robot

## What is this?

This repository contains two peer-reviewed publications describing the
development of a certifiably safe algorithm for restricting motion of
a surgical robot manipulator to a safe volume defined in software by a
series of planes fixed and oriented in space.  The robot enforces the
safe volume by producing forces opposing the direction of operator
motion when the manipulator approaches boundary limit coordinates. The
repository includes formal, machine checked proofs of the algorithm's
safe and reliable operation when interacting with the robot's
kinematics.

## Documentation

The first paper is titled

*"Certifying the Safe Design of a Virtual Fixture Control Algorithm for
a Surgical Robot"*

It presented at the International Conference of Hybrid Systems:
Computation and control in 2013. The paper describes a cooperatively
controlled skull-base surgery robot and a cooperative control
algorithm that is used to enforce safe motion constraints during
medical procedures. It then describes the analysis of the control
algorithm using differential-dynamic logic, problems with the
algorithm, its redesign, and the development of a rigorous proof of
safety, along with a machine-checked artifact certifying safety
guarantees.

Abstract:

We applied quantified differential-dynamic logic (QdL) to
analyze a control algorithm designed to provide directional
force feedback for a surgical robot. We identified problems
with the algorithm, proved that it was in general unsafe,
and described exactly what could go wrong. We then ap-
plied QdL to guide the development of a new algorithm that
provides safe operation along with directional force feedback.
Using KeYmaeraD (a tool that mechanizes QdL), we created
a machine-checked proof that guarantees the new algorithm
is safe for all possible inputs.

The second paper titled

*"Formal Methods For Robotic System Control Software"*

was published in the Johns Hopkins University Technical Digest in
2013. This paper presents the same research as the first but in
additional detail, using a tutorial style to give more background on
differential-dynamic logic, the use of quantified dL, and the
KeymaeraD tool for development and certification of the algorithm.

Abstract:

Creating software for controlling robotic machinery has unique
challenges. This article describes a formal method called
differential-dynamic logic (dL) that can help produce zero-defect
algorithms for robotic systems. We take the reader through an example
of applying dL to a version of a control algorithm used in an
experimental surgical robot. This case study is a simplified variant
of an existing control algorithm. It shows how this tool can be useful
and illustrates general principles that readers can use when applying
this technique to other systems. We describe how to model a control
algorithm for the robot and are able to prove that it safely enforces
tool movement for a single boundary.  Our proof provides a guarantee
of the control algorithm’s safe behavior for all possible inputs and
is far more comprehensive than what is possible by using testing
alone.

## About me

Work/projects: https://www.linkedin.com/in/ykouskoulas

Publications:  https://orcid.org/0000-0001-7347-7473

This repo:     https://github.com/ykouskoulas/medrobot-virtual-fixtures-proof
