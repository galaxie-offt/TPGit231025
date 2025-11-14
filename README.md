
# Projet Docker : Isolation réseau backend_net

Ce projet met en place une infrastructure Docker avec trois services :
- db : base de données MariaDB
- app : application Flask qui interroge la base
- proxy : serveur Nginx en reverse proxy

## Objectif

Empêcher la VM d'accéder directement au réseau Docker `backend_net` contenant la base de données, tout en permettant l'accès via le proxy.

## Méthodes testées pour valider la consigne

### 1. Configuration réseaux Docker

Dans `docker-compose.yml`, création des réseaux Docker `backend_net` et `frontend_net` avec sous-réseaux IP distincts pour éviter conflit avec le réseau VM 10.5.0.0/16 :

```yaml
networks:
  backend_net:
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 172.30.0.0/24
  frontend_net:
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 172.30.1.0/24
```

### 2. Vérification accès base depuis la VM

Test de connexion vers MariaDB depuis la VM, confirmant que la VM accède à la base en `backend_net`.

### 3. Contrôle interface réseau Docker

Commande `ip a` sur la VM montre l'interface Docker bridge `br-...` liée à `backend_net`, avec IP 172.30.0.1, expliquant l'accès VM → backend_net.

### 4. Méthodes pour restreindre l'accès VM → backend_net

- Suppression manuelle (temporaire) de l'interface bridge via :

```bash
sudo ip link delete br-89f753f7bad2
```

- Suppression du réseau Docker backend_net :

```bash
docker network rm backend_net
```

- Mise en place d'une règle firewall pour bloquer tout trafic de la VM vers 172.30.0.0/24 :

```bash
sudo iptables -A OUTPUT -d 172.30.0.0/24 -j DROP
```

## Conclusion

La meilleure pratique est d'utiliser une règle firewall pour bloquer la VM vers le réseau backend_net, garantissant que seul le proxy qui est sur les deux réseaux puisse communiquer avec l'application et la base.

