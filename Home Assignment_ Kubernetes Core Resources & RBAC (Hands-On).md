# **Home Assignment: Kubernetes Core Resources & RBAC (Hands-On)**

## **🎯 Assignment Objectives**

By completing this assignment, you will:

* Understand **logical separation using namespaces**

* Deploy applications using **Pods, Deployments, Services, and Ingress**

* Understand the **Deployment → ReplicaSet → Pod** relationship

* Use **ConfigMaps and Secrets** correctly

* Apply **RBAC** to isolate access within a namespace

* Verify permissions using `kubectl`

* Understand **Service types** and when to use them

* Think about **dev vs production** Kubernetes setups

---

## **🧩 Part 0 – Prerequisites**

### **Requirements**

* A running Kubernetes cluster (Minikube / Kind / Docker Desktop)

* `kubectl` installed and configured

Verify:

`kubectl cluster-info`  
`kubectl get nodes`

---

## **🧩 Part 1 – Namespace (Logical Separation)**

Namespaces provide **logical separation by default** inside a Kubernetes cluster.

### **Tasks**

1. Create a namespace named `dev`

2. Explain:

   * What a namespace is

   * Why it is considered *logical* (not physical) separation

### **Apply this YAML:**

`apiVersion: v1`  
`kind: Namespace`  
`metadata:`  
  `name: dev`

Verify:

`kubectl get namespaces`

---

## **🧩 Part 2 – Pod (Ephemeral Workload)**

A Pod is the **smallest deployable unit** in Kubernetes.

### **Tasks**

1. Deploy a Pod running `nginx`

2. Observe the Pod lifecycle

`apiVersion: v1`  
`kind: Pod`  
`metadata:`  
  `name: demo-pod`  
  `namespace: dev`  
  `labels:`  
    `app: demo`  
`spec:`  
  `containers:`  
    `- name: app`  
      `image: nginx`  
      `ports:`  
        `- containerPort: 80`

Verify:

`kubectl get pods -n dev`

❓ **Question:**  
 What happens if you delete this Pod? Who recreates it?

---

## **🧩 Part 3 – Deployment (Desired State)**

A Deployment manages Pods via ReplicaSets.

### **Tasks**

1. Deploy an application using a Deployment

2. Scale it

3. Delete a Pod and observe behavior

`apiVersion: apps/v1`  
`kind: Deployment`  
`metadata:`  
  `name: app-deployment`  
  `namespace: dev`  
`spec:`  
  `replicas: 3`  
  `selector:`  
    `matchLabels:`  
      `app: demo`  
  `template:`  
    `metadata:`  
      `labels:`  
        `app: demo`  
    `spec:`  
      `containers:`  
        `- name: app`  
          `image: nginx`  
          `ports:`  
            `- containerPort: 80`

Verify:

`kubectl get deployments,rs,pods -n dev`

❓ **Questions:**

* Which object ensures the number of Pods?

* Why should Pods not be managed directly?

---

## **🧩 Part 4 – Deployment → ReplicaSet → Pod Relationship**

### **Explanation**

* Deployment defines **desired state**

* ReplicaSet enforces **replica count**

* Pods run **containers**

### **Task**

1. Scale the Deployment:

`kubectl scale deployment app-deployment --replicas=5 -n dev`

2. Update the image:

`kubectl set image deployment/app-deployment app=nginx:latest -n dev`

❓ **Questions:**

* How many ReplicaSets exist after the update?

* Why does Kubernetes create a new ReplicaSet?

---

## **🧩 Part 5 – Service Types**

Services provide **stable networking** for Pods.

### **ClusterIP (Internal)**

`apiVersion: v1`  
`kind: Service`  
`metadata:`  
  `name: app-service`  
  `namespace: dev`  
`spec:`  
  `type: ClusterIP`  
  `selector:`  
    `app: demo`  
  `ports:`  
    `- port: 80`  
      `targetPort: 80`

### **NodePort (External – Simple)**

`apiVersion: v1`  
`kind: Service`  
`metadata:`  
  `name: app-nodeport`  
  `namespace: dev`  
`spec:`  
  `type: NodePort`  
  `selector:`  
    `app: demo`  
  `ports:`  
    `- port: 80`  
      `targetPort: 80`  
      `nodePort: 30080`

### **LoadBalancer (Cloud)**

`apiVersion: v1`  
`kind: Service`  
`metadata:`  
  `name: app-lb`  
  `namespace: dev`  
`spec:`  
  `type: LoadBalancer`  
  `selector:`  
    `app: demo`  
  `ports:`  
    `- port: 80`  
      `targetPort: 80`

❓ **Questions:**

* Which Service is internal only?

* Which Service is best for production?

---

## **🧩 Part 6 – Ingress (HTTP Routing)**

Ingress routes external HTTP traffic to Services.

`apiVersion: networking.k8s.io/v1`  
`kind: Ingress`  
`metadata:`  
  `name: app-ingress`  
  `namespace: dev`  
`spec:`  
  `rules:`  
    `- host: demo.local`  
      `http:`  
        `paths:`  
          `- path: /`  
            `pathType: Prefix`  
            `backend:`  
              `service:`  
                `name: app-service`  
                `port:`  
                  `number: 80`

❓ **Questions:**

* Does Ingress work without an Ingress Controller?

* Why not expose every Service directly?

---

## **🧩 Part 7 – ConfigMap & Secret**

### **ConfigMap**

`apiVersion: v1`  
`kind: ConfigMap`  
`metadata:`  
  `name: app-config`  
  `namespace: dev`  
`data:`  
  `ENV: dev`  
  `LOG_LEVEL: debug`

### **Secret**

`apiVersion: v1`  
`kind: Secret`  
`metadata:`  
  `name: app-secret`  
  `namespace: dev`  
`type: Opaque`  
`data:`  
  `password: cGFzc3dvcmQ=`

### **Use them in Deployment**

`env:`  
  `- name: ENV`  
    `valueFrom:`  
      `configMapKeyRef:`  
        `name: app-config`  
        `key: ENV`  
  `- name: PASSWORD`  
    `valueFrom:`  
      `secretKeyRef:`  
        `name: app-secret`  
        `key: password`

❓ **Questions:**

* Why separate config from images?

* Why should Secrets be protected with RBAC?

---

## **🧩 Part 8 – RBAC & Namespace Isolation**

### **ServiceAccount**

`apiVersion: v1`  
`kind: ServiceAccount`  
`metadata:`  
  `name: app-sa`  
  `namespace: dev`

### **Role**

`apiVersion: rbac.authorization.k8s.io/v1`  
`kind: Role`  
`metadata:`  
  `name: pod-reader`  
  `namespace: dev`  
`rules:`  
  `- apiGroups: [""]`  
    `resources: ["pods"]`  
    `verbs: ["get", "list"]`

### **RoleBinding**

`apiVersion: rbac.authorization.k8s.io/v1`  
`kind: RoleBinding`  
`metadata:`  
  `name: pod-reader-binding`  
  `namespace: dev`  
`subjects:`  
  `- kind: ServiceAccount`  
    `name: app-sa`  
    `namespace: dev`  
`roleRef:`  
  `kind: Role`  
  `name: pod-reader`  
  `apiGroup: rbac.authorization.k8s.io`

Verify:

`kubectl auth can-i get pods \`  
  `--as=system:serviceaccount:dev:app-sa \`  
  `-n dev`

❓ **Questions:**

* Why is RBAC namespace-scoped?

* What security principle does RBAC enforce?

---

## **🧩 Part 9 – Production Thinking**

### **Production Deployment Example**

`resources:`  
  `limits:`  
    `cpu: "500m"`  
    `memory: "256Mi"`  
`replicas: 3`  
`strategy:`  
  `type: RollingUpdate`

❓ **Questions:**

* What changes between dev and prod?

* Why are limits mandatory in production?

---

## **🧪 Submission Requirements**

* All YAML files applied successfully

* CLI outputs or screenshots

* Written answers to all questions

---

## **⭐ Bonus**

* Combine everything into **one YAML file**

* Deploy using:

`kubectl apply -f full-deploy.yaml`

---

