## There are four primary restart policies:
1. **no**: The default policy. If you don't explicitly set a restart policy, Docker assumes no, meaning that **the container will not restart if it stops for any reason.**
***
2. **on-failure**: This policy **restarts** the container **if** it **exits with a non-zero exit code** (i.e., when a failure occurs). Optionally, you can set the maximum number of **restart attempts** using on-failure:N, where **N** is the number of **retries**. **This is useful for transient failures** that might fix themselves upon retry but isn’t suitable for permanent failures or manual shutdowns.

Example:  
`docker run -d --restart on-failure:5 myapp`  
This command will restart the container up to 5 times if it encounters failures.
***
3. **always**: As the name suggests, Docker will **always** try to restart the container if it stops. The only **exception** is if you **manually** **stop** the container, in which case it will not restart until Docker itself restarts or you manually start the container again.  
Example:  
`docker run -d --restart always webapp`  
***
4. **unless-stopped**: Similar to always, but with one difference: **if you manually stop the container, Docker will not restart it even after a daemon restart**. This is a good option when you want containers to restart automatically after crashes or daemon restarts but not if they were intentionally stopped.  
Example:  
`docker run -d --restart unless-stopped postgres`

***
**Note**:  
**Avoid Manual Restarts**: Once a restart policy is set, **let Docker handle restarting the containers**. Manually starting or stopping them could override the policy's behavior.  
**Transient Failures**: The on-failure policy is particularly useful for services that might experience occasional errors (such as network timeouts). If the service is expected to recover automatically, this policy helps avoid manual intervention.    
**Service Restarts**: always and unless-stopped are good choices for long-running services that you want to ensure are always up, even after Docker daemon restarts.

***
**Real-world scenario**:
you want a **Redis** server to **run** as a **container** that **automatically** restarts **unless** you **intentionally** stop it.