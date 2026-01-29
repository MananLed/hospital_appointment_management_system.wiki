## Design a backend service to manage patient appointments with doctors. Track appointment status from request to completion or cancellation. Enforce valid status transitions and notify patients when appointment status changes.


# User related ops:

•	USERS#EMAIL#{email}
•	UUID#{uuid}

•	ROLE#{role}
•	UUID#{uuid}

# Department:

•	DEPARTMENTS
•	{department}

# Appointment:

•	PATIENT#UUID#{uuid}
•	DATE#{date}#DEPARTMENT#{department}#DOCTOR#UUID#{uuid}#TIME#{time}


•	DOCTOR#UUID#{uuid}#DATE#{date}
•	TIME#{time}
