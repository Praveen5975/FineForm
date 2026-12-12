# Scope and Limits

## In scope (v1)
- Phone-camera capture of squat and jump-landing
- Pose estimation and selected angle/alignment estimates where reliable
- Confidence and uncertainty shown to the user
- Cross-task linking where measurements are comparable
- Personal history and baseline
- Phase-specific explanations
- Reviewed corrective guidance and reassessment

## Out of scope
- Diagnosing injuries or medical conditions
- Predicting whether or when someone will be injured
- Guaranteeing prevention or presenting a risk score as clinical probability
- Replacing physiotherapists or physicians
- Treatment advice for existing injury or acute pain
- Lab-grade accuracy claims without validation
- Ground-reaction force or left-right weight distribution from RGB video
- A universal "injury risk score" combining unrelated measurements

## Technical limits
- **2D projection:** one camera sees a flat view of 3D movement; depth and rotation can be ambiguous.
- **Setup sensitivity:** angle, distance, frame rate, lighting, clothing, background and framing all affect results.
- **Occlusion:** hidden limbs reduce pose reliability.
- **Metric-specific validity:** a metric that works for one view or task may fail for another.
- **Knee alignment:** reported only when the view and validation support it.
- **Association is not prediction:** a deviation can be associated with injury risk in some contexts, but is not proof an injury will occur.

## Safety behaviour
- Abstain instead of guessing.
- Advise seeing a professional for pain or existing injury.
- No medical language such as "diagnosis" or "ACL risk".
