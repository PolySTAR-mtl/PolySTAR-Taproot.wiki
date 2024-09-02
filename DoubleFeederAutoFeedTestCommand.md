# DoubleFeederAutoFeedTestCommand
La classe DoubleFeederAutoFeedTestCommand hérite de tap::control::Command et est utilisée pour tester l'alimentation automatique d'un système à double alimentation (double feeder). Cette classe utilise un sous-système de double alimentation (DoubleFeederSubsystem) et des pilotes (drivers) pour contrôler et tester le comportement de l'alimentation automatique.

## Déclaration de la Classe
Voici un extrait du fichier d'en-tête (double_feeder_auto_feed_test_command.hpp) montrant la déclaration de la classe :

```cpp
namespace control
{
namespace feeder
{
class DoubleAutoFeedTestCommand : public tap::control::Command
{
public:
    /**
     * Initializes the command with the passed in FeederSubsystem. Must not be nullptr.
     *
     * @param[in] feeder a pointer to the feeder to be passed in that this command will control.
     * @param[in] drivers a pointer to the drivers needed for the command.
     */
    DoubleAutoFeedTestCommand(feeder::DoubleFeederSubsystem *const feeder, src::Drivers *drivers);
    
    void initialize() override;
    void execute() override;
    bool isFinished() override;

private:
    feeder::DoubleFeederSubsystem *const feeder;
    src::Drivers *drivers;
};
} // namespace feeder
} // namespace control 
```
## Analyse
**Héritage:** DoubleAutoFeedTestCommand hérite de tap::control::Command, ce qui signifie qu'elle est une commande pouvant être utilisée dans le cadre du système de contrôle pour exécuter des tests sur le sous-système d'alimentation.

**Constructeur:** Le constructeur prend deux paramètres :

`feeder::DoubleFeederSubsystem *const feeder`: Un pointeur constant vers le sous-système de double alimentation.
src::Drivers *drivers : Un pointeur vers les pilotes nécessaires pour la commande.
Méthodes Publiques :

`initialize()` : Prépare l'état initial nécessaire pour exécuter le test.
`execute()` : Contient la logique de test qui est exécutée à chaque appel.
`isFinished()` : Retourne un booléen indiquant si le test est terminé.
`Attributs Privés`:

`feeder` : Stocke un pointeur vers le sous-système de double alimentation.
`drivers`: Stocke un pointeur vers les pilotes utilisés.
Implémentation de la Classe
Voici un extrait des implémentations des méthodes du fichier source (double_feeder_auto_feed_test_command.cpp) :

```cpp
Copier le code
DoubleAutoFeedTestCommand::DoubleAutoFeedTestCommand(
    feeder::DoubleFeederSubsystem *const feeder,
    src::Drivers *drivers)
    : feeder(feeder),
      drivers(drivers)
{
    if (feeder == nullptr)
    {
        reportError("Feeder subsystem cannot be nullptr.");
    }
}

void DoubleAutoFeedTestCommand::initialize()
{
    // Initialization logic for testing the auto-feed system
}

void DoubleAutoFeedTestCommand::execute()
{
    // Execution logic to perform the auto-feed test
}

bool DoubleAutoFeedTestCommand::isFinished()
{
    // Determine if the auto-feed test is complete
    return false;
}
```
## Analyse
**Constructeur :** Le constructeur vérifie que le pointeur du sous-système feeder n'est pas nullptr et initialise les membres feeder et drivers. En cas de problème, il signale une erreur.

`initialize()` : Configure les conditions initiales nécessaires pour exécuter le test de l'alimentation automatique, telles que l'initialisation des moteurs ou des capteurs.

`execute()` : Contient la logique principale pour effectuer le test de l'alimentation automatique, en utilisant les pilotes (drivers) et le sous-système de double alimentation.

`isFinished()` : Vérifie si le test est terminé. Dans cet extrait, la méthode retourne toujours false, ce qui signifie que le test continue de s'exécuter.