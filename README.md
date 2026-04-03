# J9-painel
plclass MainActivity : AppCompatActivity() {      private lateinit var target: View     private var startTime: Long = 0      override fun onCreate(savedInstanceState: Bundle?) {         super.onCreate(savedInstanceState)         setContentView(R.layout.activity_main)          target = findViewById(R.id.target)          spawnTarget()          targhh
