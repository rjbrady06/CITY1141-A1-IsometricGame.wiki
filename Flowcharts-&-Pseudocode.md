# Flowcharts #

## Main Menu ## 
<img width="730" alt="Screenshot 2025-03-20 095733" src="https://github.com/user-attachments/assets/3956ff9e-197d-4bf6-a24a-5c0b889435f8" />

## Pause Menu ## 
<img width="632" alt="Screenshot 2025-03-20 105134" src="https://github.com/user-attachments/assets/3141d286-088e-4b6d-96d6-f1948a5d5834" />

## Movement ##
<img width="634" alt="Screenshot 2025-03-20 111556" src="https://github.com/user-attachments/assets/827a2d1c-f890-46de-90a5-691f8359c3c8" />

## Interaction ##
<img width="569" alt="Screenshot 2025-03-20 112423" src="https://github.com/user-attachments/assets/165d8c7a-dadd-4a05-80c8-960a5f48ef88" />

## Combat ##
![Flowchart (2)](https://github.com/user-attachments/assets/b947b3de-1953-4ddf-a6fc-d06be65599b9)



# Pseudocode #

## Main Menu ##
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.UI;
using TMPro;
public class MainMenu : MonoBehaviour
{

    public void Play()
    {
        SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex + 1);
    }

    public void Quit()
    {
        Application.Quit();
        Debug.Log("Player has quit the game");
    }

    
}

When the player clicks the "Play" button, the game will automatically load the next level or scene. This means the game progresses to the next part based on where the player currently is in the game.

When the player clicks the "Quit" button, the game will close, and a message will be shown in the background that says, "Player has quit the game." This message is not visible to players but is there for the developer to know that the quit action has occurred during testing.


## Pause Menu ##
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.UIElements;

public class PauseMenu : MonoBehaviour
{

    public GameObject pauseMenu;
    public bool isPaused;

    // Start is called before the first frame update
    void Start()
    {
        pauseMenu.SetActive(false);
    }

    // Update is called once per frame
    void Update()
    {
        if (Input.GetKeyUp(KeyCode.P))
        {
            if (isPaused)
            {
                ResumeGame();
            }
            else
            {
                PauseGame();
            }
        }
    }
    void PauseGame()
    {
        pauseMenu.SetActive(true);
        Time.timeScale = 0f;
        isPaused = true;
    }
    
    public void ResumeGame()
    {
        pauseMenu.SetActive(false);
        Time.timeScale = 1f;
        isPaused = false;
    }

    public void MainMenuBtn()
    {
        SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex - 1);
    }
}

When the game starts, the pause menu is hidden from view. This is done by setting the pauseMenu to be inactive.

The script checks if the player presses the "P" key. If the player presses "P" and the game is currently paused, the game will resume. If the game is not paused, the script will pause the game.

When the game is paused, the script makes the pause menu appear on the screen by setting it to active. It also stops the flow of time in the game, freezing everything by setting the Time.timeScale to 0. Additionally, a variable called isPaused is set to true to mark that the game is paused.

When the player decides to resume the game, the script hides the pause menu by setting it to inactive. It then restores the flow of time by setting Time.timeScale back to 1, and it changes the isPaused variable to false to indicate the game is no longer paused.

Finally, when the player presses a button to go to the main menu, the script loads the previous scene in the game, which is done by finding the scene that comes before the current one in the build index.

## Player ##
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.InputSystem;
using UnityEngine.AI;

public class PlayerController : MonoBehaviour
{
    const string IDLE = "Idle";
    const string WALK = "Walk";
    const string ATTACK = "Attack";
    const string PICKUP = "Pickup";

    string currentAnimation;

    CustomActions input;

    NavMeshAgent agent;
    Animator animator;

    [Header("Movement")]
    [SerializeField] ParticleSystem clickEffect;
    [SerializeField] LayerMask clickableLayers;

    float lookRotationSpeed = 8f;

    [Header("Attack")]
    [SerializeField] float attackSpeed = 1.5f;
    [SerializeField] float attackDelay = 0.3f;
    [SerializeField] float attackDistance = 1.5f;
    [SerializeField] int attackDamage = 1;
    [SerializeField] ParticleSystem hitEffect;

    bool playerBusy = false;
    Interactable target;

    void Awake()
    {
        agent = GetComponent<NavMeshAgent>();
        animator = GetComponent<Animator>();

        input = new CustomActions();
        AssignInputs();
    }

    void AssignInputs()
    {
        input.Main.Move.performed += ctx => ClickToMove();
    }

    void ClickToMove()
    {
        RaycastHit hit;
        if (Physics.Raycast(Camera.main.ScreenPointToRay(Input.mousePosition), out hit, 100, clickableLayers))
        {
            if (hit.transform.CompareTag("Interactable"))
            {
                target = hit.transform.GetComponent<Interactable>();
                if (clickEffect != null)
                { 
                    Instantiate(clickEffect, hit.transform.position + new Vector3(0, 0.1f, 0), clickEffect.transform.rotation); 
                }
            }
            else
            {
                target = null;

                agent.destination = hit.point;
                if (clickEffect != null)
                { 
                    Instantiate(clickEffect, hit.point + new Vector3(0, 0.1f, 0), clickEffect.transform.rotation); 
                }
            }
        }
    }

    void OnEnable()
    { 
        input.Enable(); 
    }

    void OnDisable()
    { 
        input.Disable(); 
    }

    void Update()
    {
        FollowTarget();
        FaceInteractable();
        SetAnimations();
    }

    void FollowTarget()
    {
        if (target == null) return;

        if (Vector3.Distance(target.transform.position, transform.position) <= attackDistance)
        { 
            ReachDistance(); 
        }
        else
        { 
            agent.SetDestination(target.transform.position); 
        }
    }

    void FaceInteractable()
    {
        if (agent.destination == transform.position) return;

        Vector3 facing = Vector3.zero;
        if (target != null)
        { 
            facing = target.transform.position; 
        }
        else
        { 
            facing = agent.destination; 
        }

        Vector3 direction = (facing - transform.position).normalized;
        Quaternion lookRotation = Quaternion.LookRotation(new Vector3(direction.x, 0, direction.z));
        transform.rotation = Quaternion.Slerp(transform.rotation, lookRotation, Time.deltaTime * lookRotationSpeed);
    }

    void ReachDistance()
    {
        agent.SetDestination(transform.position);

        if (playerBusy) return;

        playerBusy = true;

        switch (target.interactionType)
        {
            case InteractableType.Enemy:

                animator.Play(ATTACK);

                Invoke(nameof(SendAttack), attackDelay);
                Invoke(nameof(ResetBusyState), attackSpeed);
                break;
            case InteractableType.Item:

                target.InteractWithItem();
                target = null;

                Invoke(nameof(ResetBusyState), 0.5f);
                break;
        }
    }

    void SendAttack()
    {
        if (target == null) return;

        if (target.MyActor.health <= 0)
        {
            target = null; return;
        }
        else
        {
            Instantiate(hitEffect, target.transform.position + new Vector3(0, 1, 0), Quaternion.identity);
            target.GetComponent<Enemy>().TakeDamage(attackDamage);
        }
    }

    void ResetBusyState()
    {
        playerBusy = false;
        SetAnimations();
    }

    void SetAnimations()
    {
        if (playerBusy) return;

        if (agent.velocity == Vector3.zero)
        { 
            animator.Play(IDLE); 
        }
        else
        { 
            animator.Play(WALK); 
        }
    }
}

The script allows the player to control their character by clicking to move around the game world. When the player clicks on an object, the character will interact with it—if it's an enemy, the character will move towards it and attack when close enough; if it's an item, the character will pick it up. The character has different animations that play depending on whether they are walking, attacking, or idle. While attacking or interacting with an object, the player’s character is marked as "busy," preventing other actions until the current task is completed. The character will always face the direction of movement or the object they are interacting with, ensuring smooth and natural movement throughout the game.

## Camera Controller ##
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class CameraController : MonoBehaviour
{
    public Transform target;

    public float smoothSpeed = 8f;
    public Vector3 offset;

    void Update()
    {
        if (target != null)
        {
            Vector3 desiredPosition = new Vector3(target.position.x + offset.x, target.position.y + offset.y, target.position.z + offset.z);
            Vector3 smoothedPosition = Vector3.Lerp(transform.position, desiredPosition, smoothSpeed * Time.deltaTime);
            transform.position = smoothedPosition;
        }
    }
}

The CameraController script makes the camera follow a target (like the player) smoothly in the game. Every frame, the script checks if the target exists, and if it does, it calculates the desired position of the camera based on the target's position and a set offset (which determines how far away the camera should be from the target). Then, it smoothly moves the camera towards this position using interpolation, making the movement feel natural and fluid. The camera's position is updated to the smoothed position each frame.

## Player Manager ##
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class PlayerManager : MonoBehaviour
{
    #region Singleton
    
    public static PlayerManager instance;

    void Awake()
    {
        instance = this;
    }
    #endregion

    public GameObject player;
}

This code defines a PlayerManager that manages a single instance of a "player" object in a game. It ensures that only one PlayerManager exists throughout the game, which is achieved by using a method called the "Singleton pattern." When the game starts, the PlayerManager checks if there's already an existing instance, and if so, it destroys any duplicates to keep only one active manager. The PlayerManager also has a reference to the player in the game, so it can manage or update the player’s actions. Additionally, the PlayerManager can be set to persist across different levels of the game, making sure the player’s data or reference stays the same as you transition through scenes.

## Interaction ##
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public enum InteractableType { Enemy, Item }

public class Interactable : MonoBehaviour
{
    public Enemy MyActor { get; private set; }

    public InteractableType interactionType;

    void Awake()
    {
        if (interactionType == InteractableType.Enemy)
        { 
            MyActor = GetComponent<Enemy>(); 
        }
    }

    public void InteractWithItem()
    {
        // Pickup Item
        Destroy(gameObject);
    }
}
The Interactable script is used for objects in the game that can be interacted with, like enemies or items. When the game starts, the script checks if the object is an enemy. If it is, it assigns the MyActor property to the Enemy component of the same object. If the object is an item, the player can interact with it by calling the InteractWithItem() function, which destroys the item from the game world.


## Enemy ##

using UnityEngine;
using UnityEngine.AI;

public class Enemy : MonoBehaviour
{
    public NavMeshAgent agent;

    public Transform player;

    public LayerMask whatIsGround, whatIsPlayer;

    public float health;

    Animator animator;

    //Patroling
    public Vector3 walkPoint;
    bool walkPointSet;
    public float walkPointRange;

    //Attacking
    public float timeBetweenAttacks;
    bool alreadyAttacked;
    public GameObject sword;

    //States
    public float sightRange, attackRange;
    public bool playerInSightRange, playerInAttackRange;

    private void Start()
    {
        animator = GetComponent<Animator>();
    }
    private void Awake()
    {
        player = GameObject.Find("King").transform;
        agent = GetComponent<NavMeshAgent>();
    }

    private void Update()
    {
        //Check for sight and attack range
        playerInSightRange = Physics.CheckSphere(transform.position, sightRange, whatIsPlayer);
        playerInAttackRange = Physics.CheckSphere(transform.position, attackRange, whatIsPlayer);

        if (!playerInSightRange && !playerInAttackRange) Patroling();
        if (playerInSightRange && !playerInAttackRange) ChasePlayer();
        if (playerInAttackRange && playerInSightRange) AttackPlayer();
    }

    private void Patroling()
    {
        if (!walkPointSet) SearchWalkPoint();

        if (walkPointSet)
            agent.SetDestination(walkPoint);

        Vector3 distanceToWalkPoint = transform.position - walkPoint;

        //Walkpoint reached
        if (distanceToWalkPoint.magnitude < 1f)
            walkPointSet = false;
        
    }
    private void SearchWalkPoint()
    {
        //Calculate random point in range
        float randomZ = Random.Range(-walkPointRange, walkPointRange);
        float randomX = Random.Range(-walkPointRange, walkPointRange);

        walkPoint = new Vector3(transform.position.x + randomX, transform.position.y, transform.position.z + randomZ);

        if (Physics.Raycast(walkPoint, -transform.up, 2f, whatIsGround))
            walkPointSet = true;
    }

    private void ChasePlayer()
    {
        agent.SetDestination(player.position);
    }

    private void AttackPlayer()
    {
        //Make sure enemy doesn't move
        agent.SetDestination(transform.position);

        transform.LookAt(player);

        if (!alreadyAttacked)
        {
            ///Attack code here
            Rigidbody rb = Instantiate(sword, transform.position, Quaternion.identity).GetComponent<Rigidbody>();
            rb.AddForce(transform.forward * 32f, ForceMode.Impulse);
            rb.AddForce(transform.up * 8f, ForceMode.Impulse);
            ///End of attack code

            alreadyAttacked = true;
          
            Invoke(nameof(ResetAttack), timeBetweenAttacks);  
            animator.SetTrigger("Attack");
        }
    }
    private void ResetAttack()
    {
        alreadyAttacked = false;
    }

    public void TakeDamage(int damage)
    {
        health -= damage;

        if (health <= 0) Invoke(nameof(DestroyEnemy), 0.5f);
        animator.SetTrigger("Damage");
    }
    private void DestroyEnemy()
    {
        Destroy(gameObject);
    }

    private void OnDrawGizmosSelected()
    {
        Gizmos.color = Color.red;
        Gizmos.DrawWireSphere(transform.position, attackRange);
        Gizmos.color = Color.yellow;
        Gizmos.DrawWireSphere(transform.position, sightRange);
    }
}

The enemy AI starts by getting references to the player, its navigation agent, and animator. It constantly checks if the player is within its sight range or attack range. Based on these checks, the enemy can patrol, chase, or attack.

If the player is not in sight or attack range, the enemy randomly picks a point to patrol within a set range. It moves toward this point until it reaches it, then picks a new one.

If the player is in sight range but not close enough to attack, the enemy stops patrolling and chases the player, trying to get closer.

If the player is close enough to attack, the enemy stops moving and faces the player. It triggers an attack animation and tries to attack if it's not on cooldown. The attack is simulated by creating a weapon object and applying forces to it.

The enemy has health points, and if it takes damage, its health decreases. If its health reaches zero, it triggers a destruction sequence and disappears from the game. When taking damage, it also plays a damage animation.

To help with debugging, the enemy's sight and attack ranges are drawn as spheres in the game editor.