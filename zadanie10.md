1. 

PS C:\Users\Jakub\metody_lab\breach-checker> kubectl get pods -l app=backend
NAME                      READY   STATUS    RESTARTS      AGE
backend-5dd5cf596-g4c2w   1/1     Running   1 (13m ago)   13m
backend-5dd5cf596-v9bmx   1/1     Running   1 (13m ago)   13m
PS C:\Users\Jakub\metody_lab\breach-checker> kubectl apply -f k8s/backend.yaml
deployment.apps/backend configured
service/backend unchanged
PS C:\Users\Jakub\metody_lab\breach-checker> kubectl get pods -l app=backend
NAME                      READY   STATUS   RESTARTS      AGE
backend-fd448cb59-tckgw   0/1     Error    3 (54s ago)   72s
backend-fd448cb59-v7hlj   0/1     Error    3 (53s ago)   71s

PS C:\Users\Jakub\metody_lab\breach-checker> kubectl logs backend-fd448cb59-tckgw --previous
unable to retrieve container logs for docker://6d7e421440287b5f78f47fe0214a4bc6b6152c5e2f304f95cd2753373cf2bd59

PS C:\Users\Jakub\metody_lab\breach-checker> kubectl exec deploy/backend -- id
uid=999(appuser) gid=999(appuser) groups=999(appuser)
PS C:\Users\Jakub\metody_lab\breach-checker> kubectl exec deploy/backend -- touch /etc/test
touch: cannot touch '/etc/test': Read-only file system
command terminated with exit code 1
PS C:\Users\Jakub\metody_lab\breach-checker> kubectl exec deploy/backend -- touch /tmp/test
PS C:\Users\Jakub\metody_lab\breach-checker> kubectl exec deploy/backend -- grep CapEff /proc/1/status
CapEff: 0000000000000000
PS C:\Users\Jakub\metody_lab\breach-checker> kubectl exec deploy/log -- touch /app/test
touch: cannot touch '/app/test': Permission denied
command terminated with exit code 1

2.

PS C:\Users\Jakub\metody_lab\breach-checker> kubectl exec deploy/db -- psql -U breach -d breachdb -c "INSERT INTO leaked_hashes VALUES ('bc45408273d7e1914b741c3407b0b559764f7876');"
INSERT 0 1
PS C:\Users\Jakub\metody_lab\breach-checker> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":false}
PS C:\Users\Jakub\metody_lab\breach-checker> kubectl exec deploy/redis -- redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876
1
PS C:\Users\Jakub\metody_lab\breach-checker> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":true}
PS C:\Users\Jakub\metody_lab\breach-checker> kubectl delete pod -l app=db
pod "db-99dccd974-5v5t8" deleted from default namespace
PS C:\Users\Jakub\metody_lab\breach-checker> kubectl get pods -l app=db
NAME                 READY   STATUS    RESTARTS   AGE
db-99dccd974-4p9g5   1/1     Running   0          12s
PS C:\Users\Jakub\metody_lab\breach-checker> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":true}
PS C:\Users\Jakub\metody_lab\breach-checker> kubectl exec deploy/db -- psql -U breach -d breachdb -c "SELECT count(*) FROM leaked_hashes;"
 count
-------
    89
(1 row)

PS C:\Users\Jakub\metody_lab\breach-checker> kubectl logs -l app=backend --prefix --tail 5
[pod/backend-69db88c886-qp5zz/backend] W bazie jest 89 hashy
[pod/backend-69db88c886-qp5zz/backend] check: hash=7c4a8... cache=hit
[pod/backend-69db88c886-qp5zz/backend] check: hash=bc454... cache=miss
[pod/backend-69db88c886-qp5zz/backend] check: hash=bc454... cache=hit
[pod/backend-69db88c886-qp5zz/backend] check: hash=bc454... cache=hit
[pod/backend-69db88c886-vrz4r/backend] check: hash=7c4a8... cache=miss
[pod/backend-69db88c886-vrz4r/backend] check: hash=7c4a8... cache=hit
[pod/backend-69db88c886-vrz4r/backend] check: hash=9eee4... cache=miss
[pod/backend-69db88c886-vrz4r/backend] check: hash=bc454... cache=hit
[pod/backend-69db88c886-vrz4r/backend] check: hash=bc454... cache=miss
PS C:\Users\Jakub\metody_lab\breach-checker> kubectl exec deploy/redis -- redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876
1
PS C:\Users\Jakub\metody_lab\breach-checker> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":false}

3.

PS C:\Users\Jakub\metody_lab\breach-checker> kubectl exec deploy/frontend -- nslookup backend
Server:         10.96.0.10
Address:        10.96.0.10:53

** server can't find backend.cluster.local: NXDOMAIN

** server can't find backend.svc.cluster.local: NXDOMAIN

** server can't find backend.cluster.local: NXDOMAIN


** server can't find backend.svc.cluster.local: NXDOMAIN

Name:   backend.default.svc.cluster.local
Address: 10.110.93.91

command terminated with exit code 1

PS C:\Users\Jakub\metody_lab\breach-checker> kubectl get pods -l app=backend
NAME                       READY   STATUS    RESTARTS   AGE
backend-69db88c886-n8ds4   1/1     Running   0          4s
backend-69db88c886-qp5zz   1/1     Running   0          17m
backend-69db88c886-vrz4r   1/1     Running   0          17m

PS C:\Users\Jakub\metody_lab\breach-checker> kubectl scale deployment log --replicas 0
deployment.apps/log scaled
PS C:\Users\Jakub\metody_lab\breach-checker> '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}' | curl.exe -s -w " czas: %{time_total}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":true}
 czas: 0.015963s