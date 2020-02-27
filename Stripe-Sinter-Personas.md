**Craig** is a **Security Engineer** on the Platform Security Team at Stripe. Craig’s responsibilities are wide and vast, but in the scope of application whitelisting/blacklisting for Stripe employee devices, he is the DRI for Stripe’s macOS Software Control initiative. Due to proximity to this space, he serves as project management and technical advisor for the whitelisting/blacklisting solution replacement project at Stripe. He was part of the previous implementation to enforce an application blacklist at Stripe and is very familiar with other tools’ functionality and limitations.

One of Craig’s pain points in dealing with application whitelisting/blacklisting for Stripe is that there is a very complex, manual process to go from the app approval phase to having the app placed into the Stripe Managed Software Center. Only approved apps should be installed on Stripe devices. 

Craig empathizes with Stripe employees (aka “Stripes”) and recognizes that it is difficult for them to make the switch from a “run any app you’d like” policy to only running apps that have been approved and are available through the Managed Software Center.

Overall, Craig feels that optimization for both the end user and operator experience is key.

**Arthur** is a **Client Platform Engineer** at Stripe. His team maintains the macOS fleet at Stripe. He and his team employ CHEF for config, Munki and Home Brew for package delivery. They also maintain Stripe’s JAMF Device Enrollment Program (DEP) server.

Arthur and his team need to be able to see which apps that Stripes are attempting to install on their machines across the fleet, and which of those are blacklisted or whitelisted. His team also needs to be able to build reports on these events for review. 

Arthur wants all approved software, including tools for managing and monitoring machines, to be easily deployed using the tools and workflows they use today for distributing software across the fleet.

**Brandon** is a **Security Engineer** on the Threat Operations Team. He works on developing threat detections and engineering tools for the team. He performs data analysis on large amounts of data looking for correlations of compromise so that the team can develop detection and (incident) response notebooks to automate incident investigation data. Brandon will also help in deploying the backend server for Stripe’s application whitelisting/blacklisting solution, including adding plugins to this server that will further assist the Threat Operations Team.

Frequently, the tools Brandon users in his role lack the functionality he needs to perform his job. There is typically a significant amount of overhead required to get new features added. He would like improvements to be easier to implement.

Brandon and his team don’t want to have to determine if the tools they are using are compatible with the systems used by the Threat Operations Team and Stripe at large.

Having to hunt for problems in the tools Brandon and his team employ can divert attention from the jobs that they need to perform. Easy troubleshooting and maintenance is key. 

**Stripes (Stripe Employee Proto Persona)** need to be able to perform their jobs without having to concern themselves about the DEP or MDM tools running on their machines. Having remote management software consuming device resources can result in apps misbehaving which can prevent them from doing their jobs.

Stripes need to be made aware when the software they are trying to run on their device is not approved for use by the Stripe Platform Security Team and what steps they need to take to get new applications approved and added to the Managed Software Center.
