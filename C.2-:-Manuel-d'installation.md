# Manuel d'installation
## 1. Télécharger et installer JAVA => [Télécharger JAVA](https://www.java.com/fr/download/)
## 2. Télécharger la config de la base de donnée et l'installer sur un server MYSQL.
> -- phpMyAdmin SQL Dump
> -- version 4.9.3
> -- https://www.phpmyadmin.net/
> --
> -- Hôte : localhost:3306
> -- Généré le :  lun. 17 août 2020 à 10:23
> -- Version du serveur :  5.7.26
> -- Version de PHP :  7.4.2
> 
> SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
> SET time_zone = "+00:00";
> 
> --
> -- Base de données :  `scoutApp`
> --
> 
> -- --------------------------------------------------------
> 
> --
> -- Structure de la table `scouts`
> --
> 
> CREATE TABLE `scouts` (
>   `id` int(11) NOT NULL,
>   `totem` varchar(255) NOT NULL,
>   `nom` varchar(255) NOT NULL,
>   `prenom` varchar(255) NOT NULL,
>   `dateNaissance` date NOT NULL,
>   `adresse` varchar(255) NOT NULL,
>   `mail` varchar(255) NOT NULL,
>   `section` varchar(255) NOT NULL,
>   `fonction` varchar(255) NOT NULL,
>   `camp` int(11) NOT NULL,
>   `cotisation` tinyint(1) NOT NULL
> ) ENGINE=InnoDB DEFAULT CHARSET=utf8;
> 
> --
> -- Déchargement des données de la table `scouts`
> --
> 
> INSERT INTO `scouts` (`id`, `totem`, `nom`, `prenom`, `dateNaissance`, `adresse`, `mail`, `section`, `fonction`, `camp`, `cotisation`) VALUES
> (1, 'JAGUa', 'LEVEAU', 'ARNAUD', '1998-03-19', 'rue de léglise 22 7382 Audregnies', 'arnaudlev@hotmail.com', 'Pionniers', 'Animateur', 10, 1),
> (2, 'JAGU', 'LEVbggggg', 'AR', '1998-03-19', 'rue de léglise 22 7382 Audregnies', 'arnaudlev@hotmail.com', 'Pionniers', 'Animateur', 10, 0),
> (3, 'ARTAMI', 'LANTIER', 'ANTOINE', '1998-03-19', 'rue de léglise 22 7382 Audregnies', 'arnaudlev@hotmail.com', 'Pionniers', 'Animateur', 10, 1),
> (105, 'Tata Motors', 'Amela', 'Jacobson', '2021-03-02', '943-6917 Imperdiet Ave', 'augue@elit.com', 'Unitée', 'Animateur', 10, 0),
> (106, 'Dodge', 'Scarlett', 'Combs', '2021-06-17', 'P.O. Box 925, 7545 Dignissim. St.', 'aliquet.diam@etmagnis.co.uk', 'Pionniers', 'Animateur', 6, 0),
> (107, 'Daihatsu', 'Nina', 'Contreras', '2020-11-17', '1880 A St.', 'tellus@diam.org', 'Baladins', 'Animateur', 8, 0),
> (108, 'Dacia', 'Driscoll', 'Kerr', '2019-10-01', '928 Turpis St.', 'ipsum@egetnisi.org', 'Louveteaux', 'Animée', 5, 1),
(109, 'Maruti Suzuki', 'Jena', 'Walker', '2019-10-17', '7618 Rutrum Road', 'turpis@loremegetmollis.net', 'Unitée', 'Animateur', 6, 1),
(110, 'Porsche', 'Tanya', 'Craft', '2020-11-10', 'P.O. Box 906, 1463 Duis Rd.', 'non.hendrerit.id@semut.org', 'Pionniers', 'Animée', 6, 1),
(111, 'BMW', 'Rina', 'Graham', '2020-01-03', '7625 Sapien. Rd.', 'ut@hendrerit.co.uk', 'Pionniers', 'Animée', 9, 0),
(112, 'Isuzu', 'Brett', 'Lee', '2019-10-07', 'Ap #897-7060 Tincidunt Rd.', 'Quisque.purus@Aliquam.ca', 'Eclaireurs', 'Animateur', 10, 0),
(113, 'Fiat', 'Risa', 'Herring', '2020-08-30', 'P.O. Box 727, 6182 Urna. St.', 'iaculis.quis.pede@perconubianostra.edu', 'Baladins', 'Animée', 4, 0),
(114, 'Suzuki', 'Elaine', 'Austin', '2020-05-19', '714-6879 Penatibus Rd.', 'amet.metus.Aliquam@pellentesquemassa.edu', 'Louveteaux', 'Animateur', 7, 0),
(115, 'FAW', 'Tate', 'Benton', '2021-03-21', '773-148 Aliquam St.', 'Integer@VivamusrhoncusDonec.net', 'Pionniers', 'Animée', 8, 0),
(116, 'RAM Trucks', 'Odessa', 'Turner', '2021-01-05', 'Ap #454-8487 Sed St.', 'aptent.taciti@purusMaecenas.org', 'Louveteaux', 'Animée', 5, 0),
(117, 'Acura', 'Rudyard', 'Holmes', '2020-11-26', 'Ap #172-1588 Erat Road', 'sed@enim.org', 'Unitée', 'Animateur', 9, 1),
(118, 'Peugeot', 'Wang', 'Sims', '2019-12-19', '6282 Pede. Rd.', 'sed.dolor@pede.edu', 'Louveteaux', 'Animateur', 2, 1),
(119, 'Fiat', 'Sage', 'Barlow', '2021-03-05', '2039 Elit, Road', 'nonummy@orcitincidunt.net', 'Unitée', 'Animateur', 10, 0),
(120, 'Daihatsu', 'Wilma', 'Burks', '2020-09-27', 'Ap #178-7710 Adipiscing Road', 'pede.Suspendisse@gravidaPraesent.edu', 'Baladins', 'Animée', 4, 1),
(121, 'RAM Trucks', 'Rylee', 'George', '2021-01-11', 'Ap #209-528 Turpis Rd.', 'ligula.elit@gravidasagittisDuis.co.uk', 'Louveteaux', 'Animateur', 7, 0),
(122, 'Seat', 'Myles', 'Harrison', '2021-02-01', '7160 Eu, Av.', 'lorem.ipsum.sodales@Nunccommodo.org', 'Unitée', 'Animateur', 6, 1),
(123, 'Chevrolet', 'Hedwig', 'Hamilton', '2021-02-16', 'P.O. Box 800, 6470 Sit Avenue', 'at.risus@justonec.co.uk', 'Baladins', 'Animée', 1, 0),
(124, 'Seat', 'Hermione', 'Delgado', '2021-02-13', 'P.O. Box 213, 386 Malesuada St.', 'consequat.dolor.vitae@ridiculus.edu', 'Pionniers', 'Animateur', 9, 1),
(125, 'Kia Motors', 'Walter', 'Anthony', '2019-09-21', '309-5927 Duis St.', 'dolor.sit@consequatauctornunc.edu', 'Eclaireurs', 'Animée', 1, 0),
(126, 'Acura', 'Vladimir', 'Berger', '2021-05-01', '3024 Ultrices Rd.', 'erat.vel@nunc.ca', 'Unitée', 'Animée', 3, 1),
(127, 'Isuzu', 'Jillian', 'Norman', '2020-12-04', '3628 Dapibus Avenue', 'enim.nec@magnaPhasellusdolor.com', 'Eclaireurs', 'Animateur', 10, 1),
(128, 'Citroën', 'Sheila', 'Hickman', '2021-04-04', '418 Eu St.', 'est@vitae.edu', 'Pionniers', 'Animée', 10, 1),
(129, 'MINI', 'Raya', 'Howard', '2021-06-28', 'Ap #917-5211 Maecenas St.', 'magna.a.neque@hendreritidante.com', 'Louveteaux', 'Animateur', 7, 0),
(130, 'Chevrolet', 'Zachery', 'Bauer', '2021-05-07', '4132 Vel Ave', 'semper.auctor@acfeugiat.co.uk', 'Pionniers', 'Animateur', 9, 1),
(131, 'Fiat', 'Kamal', 'Livingston', '2020-04-14', 'Ap #410-6485 Eget, Ave', 'adipiscing.Mauris.molestie@semNulla.net', 'Louveteaux', 'Animée', 5, 0),
(132, 'Citroën', 'Oleg', 'Jones', '2020-08-12', '266-3210 Turpis. Road', 'In.nec@nequetellusimperdiet.edu', 'Unitée', 'Animée', 9, 0),
(133, 'Mitsubishi Motors', 'Macaulay', 'Reyes', '2020-12-22', 'P.O. Box 671, 5511 Tempor Street', 'neque@feugiatplaceratvelit.net', 'Eclaireurs', 'Animateur', 6, 1),
(134, 'Audi', 'Gretchen', 'Horn', '2021-07-27', 'Ap #783-2283 Justo Rd.', 'Morbi@liberomaurisaliquam.org', 'Unitée', 'Animée', 9, 1),
(135, 'FAW', 'Cooper', 'Huff', '2021-01-04', '815-7061 Leo, Road', 'at.nisi@eu.org', 'Pionniers', 'Animée', 3, 1),
(136, 'Dacia', 'Neil', 'Spence', '2020-04-23', 'P.O. Box 150, 7146 Vel St.', 'nisi.dictum@ataugueid.co.uk', 'Pionniers', 'Animateur', 3, 1),
(137, 'Hyundai Motors', 'Anastasia', 'Elliott', '2020-07-17', '1166 Sed Street', 'elit.Etiam.laoreet@Aliquamnecenim.net', 'Baladins', 'Animateur', 5, 0),
(138, 'Audi', 'Lane', 'Norris', '2021-06-04', 'Ap #187-475 Lacinia Avenue', 'enim.diam@molestiearcuSed.com', 'Pionniers', 'Animateur', 2, 1),
(139, 'Honda', 'Candice', 'Rivera', '2020-04-09', 'Ap #233-496 Sed, Rd.', 'tristique@nonummy.net', 'Pionniers', 'Animée', 6, 0),
(140, 'Renault', 'Bianca', 'Padilla', '2020-10-27', 'P.O. Box 835, 7802 Neque Street', 'eu.lacus.Quisque@fringillaest.net', 'Unitée', 'Animateur', 2, 0),
(141, 'Nissan', 'Ferris', 'Wilkinson', '2020-02-18', 'P.O. Box 294, 5482 Eu St.', 'luctus@lacusMaurisnon.co.uk', 'Louveteaux', 'Animateur', 3, 0),
(142, 'GMC', 'Emerson', 'Cole', '2020-11-28', 'Ap #559-1507 Tristique Avenue', 'mollis.Duis.sit@augue.net', 'Baladins', 'Animateur', 5, 0),
(143, 'Seat', 'Chaim', 'Goodwin', '2021-05-16', 'Ap #937-7667 Risus Rd.', 'tempor@lacus.co.uk', 'Baladins', 'Animée', 8, 0),
(144, 'Jeep', 'Kendall', 'Walls', '2019-12-15', 'P.O. Box 451, 8089 Vitae St.', 'felis.ullamcorper@luctusipsum.edu', 'Unitée', 'Animateur', 1, 0),
(145, 'Chevrolet', 'Jenna', 'Avila', '2020-07-11', 'Ap #287-7655 Nisi. Rd.', 'eu@lacinia.net', 'Unitée', 'Animée', 10, 1),
(146, 'Renault', 'Claudia', 'Ochoa', '2020-07-02', 'P.O. Box 771, 395 Nulla St.', 'magna@quama.com', 'Louveteaux', 'Animée', 9, 0),
(147, 'Mercedes-Benz', 'Aimee', 'Herring', '2019-11-23', '370-7904 Nec St.', 'commodo.ipsum@auctor.ca', 'Unitée', 'Animée', 6, 1),
(148, 'Vauxhall', 'Josephine', 'Pena', '2021-03-24', '407-9409 Adipiscing Rd.', 'risus.Donec@non.ca', 'Louveteaux', 'Animée', 2, 1),
(149, 'Lexus', 'Martha', 'Wilkinson', '2020-07-21', '616-1708 Morbi Street', 'fringilla.cursus@Integer.net', 'Unitée', 'Animée', 6, 1),
(150, 'Mazda', 'Tanek', 'Compton', '2021-06-29', '627-3734 Molestie Street', 'penatibus@mattis.com', 'Unitée', 'Animateur', 5, 0),
(152, 'Ford', 'Audra', 'Mcgowan', '2021-06-22', '681-9992 Diam. Rd.', 'Nulla.dignissim@sit.org', 'Eclaireurs', 'Animateur', 7, 0),
(153, 'BMW', 'Hamish', 'Marshall', '2020-08-29', '9205 Donec Road', 'sapien.Nunc@dictumPhasellusin.net', 'Eclaireurs', 'Animée', 3, 1),
(154, 'RAM Trucks', 'Hope', 'Hahn', '2020-11-21', '5573 Nulla Street', 'non.nisi.Aenean@leoCrasvehicula.net', 'Unitée', 'Animée', 8, 1),
(155, 'Fiat', 'Guy', 'Maddox', '2019-08-24', '970-1760 Nullam St.', 'vitae@acurna.ca', 'Pionniers', 'Animée', 5, 0),
(156, 'Suzuki', 'Rylee', 'Leonard', '2020-07-31', 'Ap #289-2804 Sem Rd.', 'tellus.Aenean.egestas@etnetuset.com', 'Louveteaux', 'Animateur', 4, 1),
(157, 'Skoda', 'Miranda', 'Martinez', '2020-07-02', '333-676 Eu Street', 'commodo.tincidunt@ornare.com', 'Louveteaux', 'Animateur', 5, 1),
(158, 'Tata Motors', 'Brian', 'Mckenzie', '2021-02-13', 'P.O. Box 540, 9214 Suspendisse Road', 'vitae@imperdiet.org', 'Baladins', 'Animée', 5, 0),
(159, 'Dacia', 'Amir', 'Mcclure', '2020-06-17', '807-7254 Nunc Avenue', 'pellentesque.Sed.dictum@lobortis.ca', 'Unitée', 'Animateur', 9, 1),
(160, 'Chevrolet', 'Elaine', 'Graham', '2021-06-22', 'Ap #160-9849 Aliquet. Rd.', 'nec.leo@montesnasceturridiculus.com', 'Unitée', 'Animateur', 4, 0),
(161, 'Audi', 'Adam', 'Nelson', '2021-07-13', '952-1145 Arcu. Street', 'dapibus.quam@nisisem.net', 'Louveteaux', 'Animée', 10, 0),
(162, 'Peugeot', 'Jonas', 'Morse', '2020-02-25', '555-8478 Non, Rd.', 'bibendum.sed.est@arcuVestibulumante.com', 'Baladins', 'Animée', 9, 1),
(163, 'GMC', 'Ivan', 'Cochran', '2019-08-18', 'P.O. Box 436, 2782 Eu Street', 'dignissim.tempor.arcu@semper.edu', 'Louveteaux', 'Animateur', 8, 1),
(164, 'Citroën', 'Gisela', 'Perez', '2019-11-30', 'P.O. Box 262, 6952 Urna Ave', 'faucibus.id@velitegestas.co.uk', 'Louveteaux', 'Animée', 5, 1),
(165, 'General Motors', 'Harrison', 'Fulton', '2021-01-22', 'Ap #474-4172 Dolor Road', 'Aenean@sitametconsectetuer.ca', 'Unitée', 'Animée', 6, 0),
(166, 'Volkswagen', 'MacKensie', 'Cherry', '2020-09-26', '596-9635 A, Street', 'ultrices.posuere.cubilia@elitpedemalesuada.edu', 'Eclaireurs', 'Animateur', 8, 1),
(167, 'Vauxhall', 'Madeson', 'Griffith', '2021-01-19', 'P.O. Box 624, 3421 Mauris St.', 'dui@arcuVestibulum.edu', 'Louveteaux', 'Animée', 10, 0),
(168, 'Mazda', 'Unity', 'Curtis', '2020-04-12', 'Ap #895-3584 Donec Road', 'dolor.Nulla@blandit.edu', 'Eclaireurs', 'Animateur', 4, 1),
(169, 'Skoda', 'Jessamine', 'England', '2020-05-23', 'P.O. Box 656, 3167 Ac Avenue', 'metus.facilisis@leoCras.net', 'Eclaireurs', 'Animateur', 7, 0),
(170, 'Mercedes-Benz', 'Lester', 'Carpenter', '2019-12-01', '4468 Bibendum. Street', 'orci.Phasellus@temporest.edu', 'Eclaireurs', 'Animateur', 7, 1),
(171, 'JLR', 'Elvis', 'Chan', '2019-10-18', '8881 Morbi St.', 'convallis.in.cursus@turpisnecmauris.ca', 'Louveteaux', 'Animée', 9, 0),
(172, 'Hyundai Motors', 'Ivor', 'Gray', '2020-02-25', 'P.O. Box 580, 7890 Malesuada St.', 'dapibus.rutrum.justo@convallisin.edu', 'Pionniers', 'Animée', 2, 0),
(173, 'Renault', 'Haley', 'Coffey', '2021-08-08', '7465 Fringilla Av.', 'enim.condimentum@SedmolestieSed.edu', 'Unitée', 'Animateur', 5, 1),
(174, 'Renault', 'Cade', 'Mcclure', '2020-01-22', '6109 Erat Road', 'Curabitur@ametdapibus.ca', 'Louveteaux', 'Animateur', 8, 0),
(175, 'Seat', 'Irma', 'Bridges', '2019-09-30', '9605 Turpis. St.', 'diam.dictum@consequatenim.edu', 'Baladins', 'Animateur', 4, 1),
(176, 'JLR', 'Gloria', 'Patton', '2020-01-30', '984-3790 Lacus. St.', 'feugiat.placerat@DuisgravidaPraesent.net', 'Louveteaux', 'Animateur', 4, 0),
(177, 'Dodge', 'May', 'Fulton', '2021-06-03', 'P.O. Box 417, 2567 Fusce Avenue', 'augue.eu@dolordapibusgravida.edu', 'Unitée', 'Animateur', 4, 1),
(178, 'Porsche', 'Emmanuel', 'Fitzgerald', '2020-01-22', 'P.O. Box 644, 4350 Sem, St.', 'ultrices.iaculis@tortoratrisus.ca', 'Louveteaux', 'Animateur', 1, 0),
(179, 'Ford', 'Paul', 'Ratliff', '2020-06-23', '4444 Aliquet Road', 'luctus@dapibusgravida.com', 'Eclaireurs', 'Animateur', 3, 0),
(180, 'Peugeot', 'Aidan', 'Mitchell', '2020-06-10', '9975 Montes, Street', 'Lorem.ipsum.dolor@scelerisque.net', 'Eclaireurs', 'Animateur', 2, 0),
(181, 'Dacia', 'Nevada', 'Waller', '2021-07-21', '6754 Morbi Av.', 'Nulla.eu@ipsum.co.uk', 'Louveteaux', 'Animée', 4, 0),
(182, 'GMC', 'Lani', 'Collier', '2020-07-29', 'Ap #417-898 Et Rd.', 'tincidunt.nibh@augue.net', 'Louveteaux', 'Animateur', 4, 0),
(183, 'Citroën', 'Anthony', 'Valencia', '2021-02-23', '165-863 Ullamcorper. Road', 'quam@ultriciesadipiscing.com', 'Eclaireurs', 'Animateur', 10, 0),
(184, 'Citroën', 'Blaze', 'Emerson', '2020-12-11', 'P.O. Box 955, 8297 Nam Street', 'Mauris@imperdietnec.com', 'Baladins', 'Animée', 4, 1),
(185, 'Mercedes-Benz', 'Dakota', 'Gould', '2021-06-24', '834-8475 Nec, Avenue', 'justo.Proin.non@eratneque.org', 'Eclaireurs', 'Animateur', 2, 1),
(186, 'Kia Motors', 'Savannah', 'Gonzalez', '2020-02-27', '216-3044 Arcu. Rd.', 'eget.massa.Suspendisse@euturpisNulla.co.uk', 'Pionniers', 'Animée', 5, 0),
(187, 'Vauxhall', 'Anika', 'Vasquez', '2020-09-05', 'P.O. Box 861, 2765 Sed Av.', 'purus.sapien@nuncest.ca', 'Pionniers', 'Animée', 3, 0),
(188, 'Peugeot', 'Bethany', 'Lara', '2021-01-16', 'Ap #939-934 Ut Avenue', 'dis.parturient.montes@penatibuset.com', 'Eclaireurs', 'Animée', 5, 0),
(189, 'MINI', 'Darrel', 'Acosta', '2019-10-09', '3048 Inceptos St.', 'eget.mollis.lectus@elementum.net', 'Louveteaux', 'Animateur', 3, 0),
(190, 'RAM Trucks', 'Leilani', 'Acosta', '2021-01-23', 'Ap #171-560 In Avenue', 'non@amet.ca', 'Baladins', 'Animée', 9, 1),
(191, 'Lincoln', 'Daria', 'Rich', '2021-03-23', '484-4410 At, St.', 'luctus@Nam.ca', 'Eclaireurs', 'Animateur', 9, 1),
(192, 'Mazda', 'Tucker', 'Boone', '2019-11-23', '7405 Phasellus Ave', 'purus@viverraDonec.org', 'Pionniers', 'Animateur', 3, 0),
(193, 'JLR', 'Kirby', 'Monroe', '2021-06-05', 'Ap #240-4024 Pharetra. Ave', 'urna@arcuSed.edu', 'Pionniers', 'Animateur', 7, 1),
(194, 'Dongfeng Motor', 'Benjamin', 'Tran', '2019-11-27', 'P.O. Box 341, 1236 Feugiat St.', 'Sed.malesuada@lectusa.com', 'Eclaireurs', 'Animateur', 1, 1),
(195, 'Daimler', 'Martina', 'Sloan', '2021-07-24', '417-2565 Cursus Rd.', 'Aliquam.fringilla.cursus@nec.edu', 'Pionniers', 'Animée', 6, 1),
(196, 'FAW', 'Blair', 'Ortega', '2019-08-26', 'Ap #331-2940 Elit, Rd.', 'hendrerit.id@eratinconsectetuer.edu', 'Baladins', 'Animée', 6, 1),
(197, 'Audi', 'Victoria', 'Blackburn', '2019-10-05', '8504 Fusce Rd.', 'non.luctus@etpedeNunc.net', 'Eclaireurs', 'Animateur', 9, 0),
(198, 'Nissan', 'Alan', 'Jennings', '2021-07-28', 'Ap #837-8952 Diam St.', 'interdum.Nunc.sollicitudin@cursus.org', 'Louveteaux', 'Animateur', 8, 1),
(199, 'Mercedes-Benz', 'Haley', 'Nguyen', '2020-05-16', '2668 Sed, Rd.', 'taciti.sociosqu@sem.com', 'Pionniers', 'Animée', 4, 1),
(200, 'MINI', 'Coby', 'Bolton', '2020-08-02', 'P.O. Box 408, 1855 Sed St.', 'metus.In@vulputate.ca', 'Louveteaux', 'Animateur', 5, 0),
(201, 'Kenworth', 'Dara', 'Floyd', '2021-05-28', '3238 Amet Street', 'a.facilisis@ultrices.ca', 'Unitée', 'Animée', 5, 0),
(202, 'Vauxhall', 'Fulton', 'Stout', '2021-03-05', 'P.O. Box 637, 1443 Fusce St.', 'lacus.vestibulum@justoProinnon.org', 'Eclaireurs', 'Animée', 5, 0),
(203, 'Mitsubishi Motors', 'Amena', 'Cannon', '2020-12-23', '165-4369 Lacus Rd.', 'commodo@ipsumdolor.co.uk', 'Louveteaux', 'Animateur', 4, 0),
(204, 'Suzuki', 'Daryl', 'Conley', '2021-02-26', '436-582 Donec Rd.', 'porta@Curabiturconsequat.ca', 'Louveteaux', 'Animée', 5, 1),
(205, 'Acura', 'Rudyard', 'Holmes', '2020-11-26', 'Ap #172-1588 Erat Road', 'sed@enim.org', 'Unitée', 'Animateur', 9, 0),
(206, 'Chevrolet', 'Hedwig', 'Hamilton', '2021-02-16', 'P.O. Box 800, 6470 Sit Avenue', 'at.risus@justonec.co.uk', 'Baladins', 'Animée', 1, 1),
(209, 'Jaguarundi', 'Leveau', 'Arnaud', '1998-03-19', 'Rue de l église 22', 'a.leveau@students.ephec.be', 'Pionniers', 'Animateurs', 5, 1),
(210, 'Jaguarundi', 'Leveau', 'Arnaud', '1998-03-19', 'Rue de l église 22', 'a.leveau@students.ephec.be', 'Pionniers', 'Animateurs', 5, 1),
(211, 'Jaguarundi', 'Leveau', 'Arnaud', '1998-03-19', 'Rue de l église 22', 'a.leveau@students.ephec.be', 'Pionniers', 'Animateurs', 5, 1),
(212, 'Jaguarundi', 'Leveau', 'Arnaud', '1998-03-19', 'Rue de l église 22', 'a.leveau@students.ephec.be', 'Pionniers', 'Animateurs', 5, 1),
(213, 'Jaguarundi', 'Leveau', 'Arnaud', '1998-03-19', 'Rue de l église 22', 'a.leveau@students.ephec.be', 'Pionniers', 'Animateurs', 5, 1),
(214, 'Jaguarundi', 'Leveau', 'Arnaud', '1998-03-19', 'Rue de l église 22', 'a.leveau@students.ephec.be', 'Pionniers', 'Animateurs', 5, 1),
(215, 'Jaguarundi', 'Leveau', 'Arnaud', '1998-03-19', 'Rue de l église 22', 'a.leveau@students.ephec.be', 'Pionniers', 'Animateurs', 5, 1),
(217, 'Jaguarundi', 'Leveau', 'Arnaud', '1998-03-19', 'Rue de l église 22', 'a.leveau@students.ephec.be', 'Pionniers', 'Animateurs', 5, 1),
(218, 'Jaguarundi', 'Leveau', 'Arnaud', '1998-03-19', 'Rue de l église 22', 'a.leveau@students.ephec.be', 'Pionniers', 'Animateurs', 5, 1),
(219, 'Jaguarundi', 'Leveau', 'Arnaud', '1998-03-19', 'Rue de l église 22', 'a.leveau@students.ephec.be', 'Pionniers', 'Animateurs', 5, 1);
> 
> --
> -- Index pour les tables déchargées
> --
> 
> --
> -- Index pour la table `scouts`
> --
> ALTER TABLE `scouts`
>   ADD PRIMARY KEY (`id`);
> 
> --
> -- AUTO_INCREMENT pour les tables déchargées
> --
> 
> --
> -- AUTO_INCREMENT pour la table `scouts`
> --
> ALTER TABLE `scouts`
>   MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=220;
## 3. Lancer l'executable 23HD.jar